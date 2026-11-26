## Simple PRNG

We need some kind of interesting data for fuzz testing, so here's some pseudo
random number generation.

TODO Move this to some separate project? Add prng to temper core?

    class Random {
      public var seed: Int = 7331;

Pretend we can get at least 32-bit signed ints, even though we're still not sure
we can promise that for all backends.

      public next(): Int {
        let a = 1_664_525;
        let c = 1_013_904_223;

Anding bits here ought to prevent negatives if 32 bits.

        seed = (a * seed + c) & randomMod;
        if (seed == randomMod) {

Rejection sampling at border. Probably something smarter to do but meh.

          next()
        } else {
          seed
        }
        return seed;
      }

Int in the range 0..&lt;end, where *end* must be greater than zero. The low
bits of this generator cycle quickly (the lowest just alternates), so use the
high 24 of its 31 bits.

      public nextInt(end: Int): Int {
        ((next() >> 7) % end) orelse panic()
      }

      public nextInts(length: Int, valueEnd: Int): List<Int> {
        let ints = new ListBuilder<Int>();
        for (var i = 0; i < length; i += 1) {
          ints.add(nextInt(valueEnd));
        }
        ints.toList()
      }
    }

    let randomMod = 0x7FFF_FFFF;

## Test Random

Int32 arithmetic wraps the same way on every backend, so the sequence should
match everywhere.

    test("random") { test =>
      let ints = new Random().nextInts(5, 100);
      assertIntsEqual(test, ints, [99, 25, 59, 17, 48]);
    }
