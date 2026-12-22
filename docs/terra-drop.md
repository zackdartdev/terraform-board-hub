# Terra Drop

Sends files straight from one device to another on the same network. The files don't pass through our server.

## Use it

1. Open *Terra Drop* on both devices.
2. Signed in to the same account, they find each other. Otherwise, type the eight-character code shown on one of them.
3. Pick the files. The other device has to accept before anything is transferred.

Limits: 50 files and 1 GB per transfer, 12 devices per room.

## How it works

The server only introduces the devices. They then open a WebRTC data channel between them, encrypted with DTLS, and the file goes through it.

There is no relay on purpose. A relay would make transfers work anywhere, and would also put your files on a server. The cost of that choice is that devices on different networks can't connect.

## If the devices don't see each other

- Check that both are on the same Wi-Fi. Guest networks often isolate devices from each other.
- Turn off the VPN on both.
- Keep the page or app open and the screen on.
- Try the code instead of the account.
