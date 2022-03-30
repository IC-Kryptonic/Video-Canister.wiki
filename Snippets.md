Decoding wallet response:
```
const raw_response = walletResponse.Ok.return;

IDL.decode([], Buffer.from(raw_response))[0];
```