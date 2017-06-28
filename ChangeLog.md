For ChangeLog entries prior to version 2.0.10, please see [our old trac page](http://wand.net.nz/trac/libprotoident/wiki/ChangeLog).

## libprotoident-2.0.11 (Coming soon)
IMPORTANT: The bundled libprotoident tools are now dependent on libtrace 4 and libflowmanager 3, due to the new parallel support. The tools in this release will NOT build against older versions of these libraries.

### Bug Fixes
 * Fixed bad length calculation when matching Taobao.
 * Fixed possible buffer overflow in output for libprotoident tools (Thanks to Jeroen Roovers for assisting with this).

### New Features
 * lpi_protoident, lpi_find_unknown and lpi_arff tools are now compatible with parallel libtrace, so can achieve much better performance when reading from parallel-capable input sources.

### New protocols
 * 360 Safeguard P2P
 * 4D
 * Ace Stream
 * appear.in
 * Ark: Survival Evolved
 * Bitcoin
 * Black Desert Online
 * Chivalry
 * Crossfire
 * Crossout
 * Dahua
 * Dash
 * Destiny
 * Dianshijia
 * Dogecoin
 * Douyu
 * Doyo P2P
 * Facebook TURN
 * Fuckcoin
 * Gears of War
 * GIOP
 * Glupteba Malware
 * Gordon Ramsey Dash
 * GoToMeeting
 * Graal Online Era
 * Halo Online
 * Heroes of the Storm
 * IDriveSync
 * IPSharkk
 * LifeForge
 * Maplestory China
 * N2Ping
 * NDT Throughput Test
 * Netcat CCTV UDP
 * .NET MFP
 * Nintendo
 * ourWorld
 * Panda.tv
 * Portmap RPC
 * PS4 Remote Play
 * QCloud Interactive Live Video
 * QQ Weiqi
 * RDP over UDP
 * RealVNC
 * Relay
 * Rising Storm
 * Snap VPN
 * Speedin
 * Star Citizen
 * Steam In Home Broadcast
 * Tanki X
 * Tencent WNS
 * The Crew
 * Tom Clancy's The Division
 * TurboVPN
 * Twitcasting
 * Ubisoft Games
 * Umeye
 * Vainglory
 * VPN Master
 * Webex

### Improved Protocols
 * 360 Safeguard
 * BaiduYun P2P
 * DOTA2
 * Facebook Zero
 * Forticlient SSL VPN
 * Kakao
 * Minecraft
 * Mongo
 * Notes RPC
 * NTP Reflection
 * OpenVPN
 * PPLive
 * PPStream
 * QQ Live
 * RTMP
 * Runescape
 * Speedtest
 * Telegram
 * Viber
 * Vivox
 * Warthunder
 * Wechat
 * WhatsApp
 * Xunlei
 * Zoom

## New File Signatures
 * CoralReef trace files
 * LZMA
 * TIFF
 * VBSP

## libprotoident-2.0.10 (2017-01-06)

### Bug Fixes
 * Fixed bug where TCP keep alive packets were being treated as payload bearing.

### New protocols
 * BACnet
 * Maxicloud

### Improved protocols
 * Aachen UDP
 * Avast Secure DNS
 * Baidu Yun P2P
 * Facebook Messenger
 * Facebook Zero
 * FASP
 * ISAKMP
 * QUIC
 * STUN
 * Taobao
 * Viber
 * Weibo
 * WhatsApp
 * Zoom
