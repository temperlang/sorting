# Powersort

Powersort is the [new default sorting algorithm in Python 3.11][python311]. It's
a stable sorting algorithm with some good properties. Code here is based on the
[reference implementation by Sebastian Wild][powersort].

## Simple Function

If you just want simple stable sorting, using this.

    export let powersort<T>(
      items: ListBuilder<T>, compare: fn (T, T): Int
    ): Void {
      new Powersorter(compare).sort(items)
    }

## Class

Using the class directly provides more options and allows for retaining a single
buffer across multiple sorts.

    export class Powersorter<T>(

## Compare

Parameterize the `compare` function at the instance level for convenience.

      public compare: fn (T, T): Int,

## Options

      public minRunLength: Int = 24,

    ) {

## Sort

We effectively sort in place, although using a separate buffer. Timsort often
can get by on less buffer size than the list being sorted, but at least in the
reference implementation, powersort needs more.

      public sort(items: ListBuilder<T>): Void {

Just short circuit if we have a short list. Run prefix extension also has
similar short circuiting.

        if (items.length < 2) {
          return;
        }

So we now know we have at least one value we can bad the buffer with. They want
items.length + 2 in the reference implementation.

        fill(buffer, items.length + 2, items[0]);
        powerSortPaper(items, 0, items.length);
      }

## Power Sort Paper

The reference implementation defaults `usePowerIndexedStack` to `false`, which
results in using the paper version of the algorithm. The relevant comment says,
"no measurable difference".

Meanwhile, code comments also say:

> sorts [begin,end), assuming that [begin,leftRunEnd) and [rightRunBegin,end)
> are sorted

      private powerSortPaper(
        items: ListBuilder<T>,
        begin: Int,
        end: Int,
      ): Void {
        let length = end - begin;
        let maxStackHeight = floorLog2(length) + 1;

And in the reference implementation, they can allocate the stack array on the
call stack, but we can't do that here. But do make separate int arrays in hope
that's more efficient for more backends.

        let beginStack = new ListBuilder<Int>();
        let powerStack = new ListBuilder<Int>();
        fill(beginStack, maxStackHeight, 0);
        fill(powerStack, maxStackHeight, 0);
        var top = 0;

        let runA = new RunPower(
          begin, extendAndReverseRunEnd(items, begin, end, compare), 0
        );
        extendToMinRunLength(items, end, runA);
        let runB = new Run();
        while (runA.end < end) {
          runB.begin = runA.end;
          runB.end = extendAndReverseRunEnd(items, runA.end, end, compare);
          extendToMinRunLength(items, end, runB);
          runA.power = nodePowerDiv(
            0, length, runA.begin - begin, runB.begin - begin, runB.end - begin
          );

Invariant: Powers on stack must be increasing from bottom to top.

          while (powerStack[top] > runA.power) {
            let topBegin = beginStack[top];
            top -= 1;
            mergeRunsBasic(
              items, topBegin, runA.begin, runA.end, buffer, compare
            );
            runA.begin = topBegin;
          }

Store updated runA to be merged with runB at power k. And reuse objects to avoid
excess garbage.

TODO Value structs in Temper could simplify the stack.

          top += 1;
          beginStack[top] = runA.begin;
          powerStack[top] = runA.power;
          runA.begin = runB.begin;
          runA.end = runB.end;
          runA.power = 0;
        }
        // assert(runA.end == end);
        while (top > 0) {
          let topBegin = beginStack[top];
          top -= 1;
          mergeRunsBasic(items, topBegin, runA.begin, end, buffer, compare);
          runA.begin = topBegin;
        }
      }

      private extendToMinRunLength(
        items: ListBuilder<T>,
        end: Int,
        run: Runny,
      ): Void {
        let length = run.length;
        if (length < minRunLength) {
          run.end = end.min(run.begin + minRunLength);
          let beginUnsorted = run.begin + length;
          insertionSort(items, run.begin, run.end, beginUnsorted, compare);
        }
      }

      private buffer: ListBuilder<T> = new ListBuilder<T>();
    }

## Node Power

The reference has multiple implementations for node power where the default has
no looping at all, but it wouldn't be easy to implement in Temper today. This
"div" version seems the most straightforward. I'm not sure if it effects the big
O.

    let nodePowerDiv(
      begin: Int, end: Int, beginA: Int, beginB: Int, endB: Int
    ): Int {
      let twoN = 2 * (end - begin);
      let n1 = beginB - beginA;
      let n2 = endB - beginB;
      var a = 2 * beginA + n1 - 2 * begin;
      var b = 2 * beginB + n2 - 2 * begin;
      var k = 0;
      while ((b - a <= twoN && a / twoN == b / twoN) orelse panic()) {
        a *= 2;
        b *= 2;
        k += 1;
      }
      k
    }

## Run Types

As in, these relate to runs or sequences of items. We don't typically control
whether immutable slices of immutable lists are full copies or not, so make a
custom type where we know we aren't making copies.

    interface Runny {
      public get begin(): Int;
      public get end(): Int;
      public set end(value: Int): Void;
      public get length(): Int { end - begin + 0 }
    }

    class Run(
      // public items: Listed<T>,
      public var begin: Int = 0,
      public var end: Int = 0, // items.length,
    ) extends Runny {}

    class RunPower(
      // public items: Listed<T>;
      public var begin: Int = 0,
      public var end: Int = 0,
      public var power: Int = 0,
    ) extends Runny {}

    class RunBeginPower(
      // public items: Listed<T>,
      public var begin: Int = 0,
      public var power: Int = 0,
    ) {}

## Support

### Fill

TODO Clear and fill methods on ListBuilder.

    let fill<T>(list: ListBuilder<T>, minLength: Int, item: T): Void {
      while (list.length < minLength) {
        list.add(item);
      }
    }

### Floor Log2

Shift down to count the bits above the highest one. Like the reference, give 0
for 0 and negative numbers.

    let floorLog2(n: Int): Int {
      var log = 0;
      var rest = n >> 1;
      while (rest > 0) {
        log += 1;
        rest = rest >> 1;
      }
      log
    }

    test("floor log2") {
      assert(floorLog2(0) == 0);
      assert(floorLog2(1) == 0);
      assert(floorLog2(2) == 1);
      assert(floorLog2(3) == 1);
      assert(floorLog2((2.0 ** 24.0 - 1.0).toInt32Unsafe()) == 23);
      assert(floorLog2((2.0 ** 24.0).toInt32Unsafe()) == 24);
      assert(floorLog2(0x7FFF_FFFF) == 30);
    }

## Tests

    test("sort") { test =>
      let ints = [4, 5, 1, 2, 3].toListBuilder();
      let sorted = [1, 2, 3, 4, 5];

Current Temper fails to parse a bare `fn` literal as a property value in this
object literal, so it's in parentheses.

      let sorter = {
        class: Powersorter,
        compare: (fn (a: Int, b: Int): Int { a - b }),

Keep `minRunLength` short for testing so we don't `insertionSort` everything.

        minRunLength: 3,
      };
      sorter.sort(ints);
      assertIntsEqual(test, ints, sorted);
    }

[powersort]: https://github.com/sebawild/powersort/blob/48e31e909280ca43bb2c33dd3df9922b0a0f3f84/src/sorts/powersort.h
[python311]: https://docs.python.org/release/3.11.0/whatsnew/changelog.html
