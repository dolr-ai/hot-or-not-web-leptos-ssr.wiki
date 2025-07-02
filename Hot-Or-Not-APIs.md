# Hot Or Not REST APIs

## Endpoint

Prod - https://yral.com/

## Keywords

### SATs

Satoshis
1e8 sats = 1 BTC

### `<Nat>`

BigInt with arbitrary precision. Encoded to JSON as a list of 32-bit integer values in Big Endian encoding.

Converting Serialized Nat to JS BigInt:
```js
// example serialized Nat
const serNat = new Uint32Array([4287376357, 1545550479, 1899923286, 2650316877, 1093695726, 3642517341, 460737271, 353909615]);
const rawBuf = Buffer.copyBytesFrom(serNat);
rawBuf.reverse();
// 9541384348283910805409250845774078305417477210061026956453512132438522604517n
const bigIntVal = BigInt(`0x${rawBuf.toString("hex")}`);
```

Converting JS BigInt to Serialized Nat:
```js
function bufferToUint32ArrayPadded(buffer) {
  const remainder = buffer.length % 4;
  if (remainder === 0) {
    return new Uint32Array(buffer.buffer, buffer.byteOffset, buffer.length / 4);
  }

  // Create a new Buffer with padding
  const paddedLength = buffer.length + (4 - remainder);
  const paddedBuffer = Buffer.alloc(paddedLength);
  buffer.copy(paddedBuffer);

  return new Uint32Array(paddedBuffer.buffer, paddedBuffer.byteOffset, paddedLength / 4);
}

function bigintToHexPadded(value) {
  let hex = value.toString(16); // Convert to hex
  if (hex.length % 2 !== 0) {
    hex = '0' + hex; // Pad to even length
  }
  return hex;
}

const bigIntVal = BigInt("9541384348283910805409250845774078305417477210061026956453512132438522604517");
let rawBuf = Buffer.from(bigintToHexPadded(bigIntVal), "hex")
rawBuf.reverse()
const serNat = Array.from(bufferToUint32ArrayPadded(rawBuf))
console.log(serNat)
```

## APIs

### Vote With Cents on Post

```jsonc
POST /api/vote

{
  "sender": "/* Principal, string encoded */",
  "req": {
    "post_canister": "/* Canister ID of the post to vote on, string encoded */",
    "post_id": 123, // Post ID of the post to vote on
    "vote_amount": 10, // Amount of cents to vote (max 20 right now, see https://github.com/dolr-ai/yral-common/blob/master/hon-worker-common/src/limits.rs#L27)
    "direction": "Hot", // Either "Hot" or "Not"
  },
  "sig": {/* Yral Signature (more details below), JSON encoded */},
  "prev_video_info": [
    "/* Principal, string encoded */",
    14413 /* (post id) */
  ] // must be null if not available
}
```

To generate the signature: https://github.com/dolr-ai/yral-common/blob/master/hon-worker-common/src/lib.rs#L177

**About Previous Video Info**

Passing the `"prev_video_info"` parameter is important to ensure that the game works fine. It is the post canister id and the post id of the post that appeared above the current post. If prev_video_info is not available (e.g first video in the feed), pass `null`

**Response**:

If user won:
```jsonc
{
  "game_result": {
    "Win": {
      "win_amt": /* <Nat>, amount of SATs won */,
      "updated_balance": /* <Nat>, user balance */
    }
  }
}
```

If user lost:
```jsonc
{
  "game_result": {
    "Loss": {
      "lose_amt": /* <Nat>, amount of SATs lost */,
      "updated_balance": /* <Nat>, user balance */
    }
  }
}
```

Rust decleration: https://github.com/dolr-ai/yral-common/blob/master/hon-worker-common/src/lib.rs#L101