## Ranges

Interface: 

* `from`: Start of the range 0-based. Always relative to the sense strand.
* `length`: Can be 0.
* `reverse`: Which strand the range applies to.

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