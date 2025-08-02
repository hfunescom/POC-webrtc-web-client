# ePortero WebRTC Client

This demo uses Socket.IO to set up a simple WebRTC connection.

## STUN configuration
A free STUN server (`stun.l.google.com:19302`) is configured when creating the RTCPeerConnection so peers behind NAT can establish a connection.

## Device selection
Scanning a QR code is no longer necessary. The page now shows two buttons that
initiate a call to a predefined device ID.

- **Llamar al Dispositivo A** &rarr; uses ID `5551111111`.
- **Llamar al Dispositivo B** &rarr; uses ID `5552222222`.

Pressing either button starts the WebRTC signaling process using the existing
Socket.IO channel.
