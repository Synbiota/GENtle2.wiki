## Ranges

Interface: 

* `from`: Start of the range 0-based. Always relative to the sense strand.
* `length`: Can be 0.
* `reverse`: Which strand the range applies to.
* `to`: Value is exclusive (previously was inclusive for forward strand).  Will always be `>= from`.

```js
class Range {
  from: number;
  size: number;
  reverse: boolean;
  constructor({from, size, reverse = false}) {
    this.from = from;
    this.size = size;
    this.reverse = reverse;
  }
  get to() { return this.from + this.size; }
}

```
Range model added with https://github.com/Synbiota/GENtle2/commit/f1a2b72fbaaa2848b5bb8939ae7861e8583b5bfb
