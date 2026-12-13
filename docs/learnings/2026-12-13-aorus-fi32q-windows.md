# The AORUS FI32Q from Windows: two DDC paths, and which one can switch back

Created: 2026-12-13 09:20 -06:00 · Edited: 2026-12-13 09:20 -06:00

Evidence behind the Windows-port decision (`D24`) and the "back to the PC" risk (`RR10`). Two sessions:
the 2026-11-08 cable tests, which lived only in the agent's notes until this file, and the 2026-12-13 USB
tests, run from WSL through Windows PowerShell on the owner's PC. Nothing here was written to the monitor:
every transaction was a DDC/CI *Get*. The one write family tested (input switching, 2026-11-08) was done
with the owner at the desk.

## The desk

| Source | Cable to the FI32Q | Also |
|---|---|---|
| This PC (Windows 11, WSL2) | DisplayPort, plus USB-B upstream (connected since 2026-11-08) | Dell G3223D on HDMI |
| Beelink (Proxmox, Debian, Home Assistant, headless) | HDMI 1 | no USB to the monitor |

## Path 1 — the video cable (dxva2, Windows' public DDC/CI API)

Tested 2026-11-08 with `GetVCPFeatureAndVCPFeatureReply` and `SetVCPFeature` from `dxva2.dll`,
re-read 2026-12-13.

| Finding | Detail |
|---|---|
| Reads work from every link, active or not | brightness, contrast, power (`0xD6`), input (`0x60`) all answer over DP while the monitor shows HDMI 1 |
| `0x60` reads correctly | `0x0F` = DP, `0x11` = HDMI 1; today `0x0F`, max 3 |
| `0x60` **writes are ignored** | on every link; the FI32Q does not switch input through the VESA code |
| Gigabyte's `E0 2D` **write switches the input** | `SetVCPFeature(0xE0, 0x2D00 or n)`, n: 0 HDMI 1, 1 HDMI 2, 2 DP, 3 USB-C |
| …but **only from the input on screen** | sent over the inactive DP link it is silently dropped, so the PC can send the monitor to the Beelink and cannot bring it back |
| The monitor returns to HDMI 1 by itself | after a period of PC inactivity; cause unknown on 2026-11-08, a suspect appears below |

Windows names the panel `Generic PnP Monitor` on the dxva2 handle; WMI (`WmiMonitorID`) has it as `AORUS FI32Q`.
The Dell on the same PC reads `0x60` as `0x1212` with max 6939 through dxva2, which is not a valid reply;
that is a Dell-over-HDMI oddity for the port to handle, not an FI32Q fact.

## Path 2 — the USB-B cable (Realtek HID bridge)

With the USB-B cable in, Windows enumerates `USB\VID_0BDA&PID_1100` (Realtek, "HID Device") under the
monitor's own Realtek hub (`0BDA:5411`), exposing one HID collection: usage page `0xFFDA`, usage `0xDA`,
input report 193 bytes and output report 193 bytes as Windows counts them (192 plus the report-id byte),
no feature report. This is the device OSD Sidekick talks to; `SidekickPIPESvr.exe` was running during the
test and did not block a shared open.

The bridge forwards an I2C transfer to the scaler at `0x6E`, so the payload is plain DDC/CI. Frame layout
from the community decompilation of Gigabyte's `RtHIDLib.dll` (sources below), confirmed here:

```
write (SetOutputReport, 193 bytes, byte 0 = report id 0, then the 192-byte report):
  report[0..1] = 40 c6     report[6] = payload length     report[8..10] = 6e 00 80
  report[0x40..] = DDC payload, e.g. Get VCP:  51 82 01 <code> <xor>
                               or Get Gigabyte: 51 83 01 e0 <code> <xor>
read request (SetOutputReport):  40 d6 51 00 00 00 <len> 00  6e 01 80    then ~70 ms, then GetInputReport
reply (input report, after the report-id byte):  6e 88 02 00 <code...> <type> maxH maxL curH curL <xor>
```

The checksum is the XOR of the payload bytes. Pacing matters: ~90 ms between the Get and the read request,
~120 ms between transactions, and a retry when the reply does not echo the code.

### Readings, 2026-12-13 09:15, monitor showing DP

| Request | Reply (hex, after the `6e 88 02 00` header) | Current | Max | Meaning |
|---|---|---|---|---|
| `10` brightness | `10 00 00 64 00 32 f2` | 50 | 100 | |
| `12` contrast | `12 00 00 64 00 32 f0` | 50 | 100 | |
| `60` input | `60 00 00 03 00 0f d8` | 0x0F | 3 | DP, agrees with dxva2 |
| `e0 2d` Gigabyte input | `e0 2d 00 03 00 02 78` | 2 | 3 | DP in Gigabyte's numbering |
| `e0 69` KVM owner | `e0 69 00 01 00 00 3c` | 0 | 1 | USB-B, this PC |
| `e0 6b` video input bound to USB-B | `e0 6b 00 03 00 00 3c` | **0** | 3 | **HDMI 1** |
| `e0 6c` video input bound to USB-C | `e0 6c 00 03 00 03 38` | 3 | 3 | Type-C |
| `e0 5e` model string | `e0 5e ff 46 49 33 32 51 a8` | — | — | ASCII `FI32Q` |
| `e0 0e` PiP/PbP mode | `e0 0e 00 02 00 00 58` | 0 | 2 | off |

Three consequences:

1. **The USB path answers regardless of the video link.** It is the monitor's USB hub talking to its
   scaler, not the DisplayPort AUX channel, so nothing in it depends on which input is displayed. That
   makes it the candidate route for "back to the PC". **Untested:** whether an `E0 2D` *write* over USB
   is honoured while HDMI 1 is on screen. That test is `O18` and needs the owner at the desk (`RR7`).
2. **The KVM table binds this PC's USB-B to HDMI 1**, while the PC's video is on DP. The FI32Q's KVM
   follows that table when it decides which input goes with the active USB host, so this is the leading
   suspect for the unexplained return to HDMI 1. The fix is one write, `E0 6B` = 2 (DP), also in `O18`.
3. **Gigabyte's vendor codes read back over USB**, so a Windows port can show the real state of the KVM,
   PiP mode and input without guessing. Over the video cable `E0` codes were not tried as reads.

## Prior art (none of it run; read only)

| Project | What it proved | Used for |
|---|---|---|
| kelvie/gbmonctl (Go) and kelvie's reversing gist | the `40 c6 … 51 8x 03` write frame from a Wireshark capture of OSD Sidekick; tested on M27Q, M32U, M32Q, M32QC, M28UC | frame shape, opcode table |
| rimexe0/megabyte (Swift, M28U) | decompiled OSD Sidekick and `RtHIDLib.dll`: the **read** sequence (`40 d6 … 6e 01 80` then GetInputReport), the XOR checksum, the full `E0` table including `69` KVM and `6B`/`6C` KVM input mapping | the read path used above, verbatim |
| jrimmer/aorus-ctl (Swift, CO49DQ) | the 28-byte report descriptor (no report-id item, exactly 192 bytes on the wire); direct IOKit callers must not send 193 bytes | the Mac side, if the FI32Q ever meets the Mac |
| MarekPrzydanek/GigabyteMonitorController (.NET, HidLibrary) | the KVM toggle from C#, and "you can call it only from the computer connected to the currently selected KVM option" | confirms Windows HID needs the leading report-id byte |
| P403n1x87/m27q (Python, PyUSB) | the older M27Q uses a VIA billboard device (`2109:8883`) with control transfers, not the Realtek HID | why the FI32Q is the Realtek family, not that one |

aorus-ctl reports that standard-code writes (brightness, contrast) over HID were *ignored* on the CO49DQ
while vendor writes applied; megabyte reports both applied on the M28U. Which the FI32Q does is unknown
until a write is tried.

## The probe

Read-only, run from WSL as `powershell.exe -EncodedCommand` with the script below encoded UTF-16LE. The
device path is the HID interface of `HID\VID_0BDA&PID_1100` with the HID class GUID appended.

```powershell
Add-Type @"
using System; using System.Runtime.InteropServices; using Microsoft.Win32.SafeHandles;
public static class H {
 [DllImport("kernel32.dll",SetLastError=true,CharSet=CharSet.Unicode)] public static extern SafeFileHandle CreateFile(string f,uint a,uint s,IntPtr sa,uint c,uint fl,IntPtr t);
 [DllImport("hid.dll",SetLastError=true)] public static extern bool HidD_SetOutputReport(SafeFileHandle h,byte[] b,int l);
 [DllImport("hid.dll",SetLastError=true)] public static extern bool HidD_GetInputReport(SafeFileHandle h,byte[] b,int l);
}
"@
$path='\\?\HID#VID_0BDA&PID_1100#8&81d3bd1&0&0000#{4d1e55b2-f16f-11cf-88cb-001111000030}'
$script:dev=[H]::CreateFile($path,[uint32]3221225472,[uint32]3,[IntPtr]::Zero,3,0,[IntPtr]::Zero)   # GENERIC_READ|WRITE, shared
function I2cWrite([byte[]]$p){ $r=New-Object byte[] 193; $r[1]=0x40;$r[2]=0xc6;$r[7]=$p.Length;$r[9]=0x6e;$r[11]=0x80
  [Array]::Copy($p,0,$r,1+0x40,$p.Length); return [H]::HidD_SetOutputReport($script:dev,$r,193) }
function I2cRead([int]$len){ $r=New-Object byte[] 193; $r[1]=0x40;$r[2]=0xd6;$r[3]=0x51;$r[7]=$len;$r[9]=0x6e;$r[10]=1;$r[11]=0x80
  if(-not [H]::HidD_SetOutputReport($script:dev,$r,193)){return $null}; Start-Sleep -m 70
  $i=New-Object byte[] 193; if(-not [H]::HidD_GetInputReport($script:dev,$i,193)){return $null}; return ,($i[1..$len]) }
function GetVCP([byte[]]$code){ for($t=0;$t -lt 3;$t++){ $m=@(0x51,(0x81+$code.Length),0x01)+$code; $x=0; foreach($b in $m){$x=$x -bxor $b}; $m+=,$x
  if(-not (I2cWrite ([byte[]]$m))){return $null}; Start-Sleep -m 90; $rep=I2cRead 16; Start-Sleep -m 120
  if($rep -and $rep[0] -eq 0x6e -and $rep[4] -eq $code[0] -and ($code.Length -eq 1 -or $rep[5] -eq $code[1])){ return ,$rep } }; return ,$rep }
foreach($c in @([byte[]]@(0x10),[byte[]]@(0xe0,0x2d),[byte[]]@(0xe0,0x69),[byte[]]@(0xe0,0x6b))){ $r=GetVCP $c; ($r|%{'{0:x2}' -f $_}) -join ' ' }
$script:dev.Close()
```

The PowerShell traps met on the way: `0xC0000000` as a literal becomes a negative `Int32` and the handle
silently fails to open (cast with `[uint32]`); a `$null` handle then surfaces as "SafeHandle cannot be
null" from the first P/Invoke; and with stdout piped to WSL, PowerShell's error stream arrives as CLIXML,
so redirect all streams to a file.

## Toolchain state on the PC, 2026-12-13

.NET runtimes 8.0.34 and 10.0.16 (including WindowsDesktop) are installed; **no SDK**. The agent's
`winget install Microsoft.DotNet.SDK.10` was refused by the Claude Code permission layer, so the memory
test build that `D24` waits on (NFR2, under 30 MB idle) cannot run until the owner installs the SDK.
`winget` itself is present. Windows PowerShell 5.1 is the only PowerShell.

## Sources

- kelvie/gbmonctl — https://github.com/kelvie/gbmonctl ; reversing gist — https://gist.github.com/kelvie/fa562c4643c4abc8d91bb192b325995b
- rimexe0/megabyte, `re/PROTOCOL.md`, `Sources/Megabyte/HIDBridge.swift`, `DDCLink.swift` — https://github.com/rimexe0/megabyte
- jrimmer/aorus-ctl, `docs/protocol.md`, `docs/ddc-vendor-commands.md` — https://github.com/jrimmer/aorus-ctl
- MarekPrzydanek/GigabyteMonitorController — https://github.com/MarekPrzydanek/GigabyteMonitorController
- P403n1x87/m27q — https://github.com/P403n1x87/m27q
- Session artefacts (scratch, not committed): `desk.ps1`, `hid.ps1`, `hidread2.ps1`, and the raw log quoted in the readings table.
