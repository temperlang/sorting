## Fuzz Testing

Verify that we can sort longer lists correctly and stably.

    test("fuzz sorting") { test =>
      let entries = new ListBuilder<Entry>();
      let random = new Random();
      let categoryCount = 3;
      for (var id = 0; id < 100; id += 1) {

Always ascend id, but randomly mix up a few categories.

        entries.add({ id, category: random.nextInt(categoryCount) });
      }

If we sort by category, then `id` should still be ascending within each group.

      let compareId(a: Entry, b: Entry): Int { a.id - b.id }
      powersort(entries, compareCategory)

First check that the categories are sorted but that the ids as a whole aren't.

      assertSorted(test, entries, compareCategory);
      assertUnsorted(test, entries, compareId);

Within each group, check for sorted ids.

      for (var category = 0; category < categoryCount; category += 1) {
        let group = entries.filter { a => a.category == category };
        assertSorted(test, group, compareId);
      }
    }

We want a type with secondary data to make sure the order hasn't changed.

    class Entry(
      public id: Int,
      public category: Int,
    ) {
      public toString(): String {
        "Entry { id: ${id.toString()}, category: ${category.toString()} }"
      }
    }

## Fuzz Against a Reference

Compare with a reference stable sort on many random lists: random keys with
few or many duplicates, ascending, descending, and sawtooth runs, at several
lengths and run lengths. The reference picks entries key by key, each time
scanning in the original order, so it's plainly stable, if slow.

    test("fuzz against reference stable sort") {
      let random = new Random();
      let minRunLengths = [2, 3, 24];
      for (var trial = 0; trial < 300; trial += 1) {
        let length = random.nextInt(260);
        let keyEnd = 1 + random.nextInt(length + 1);
        let shape = random.nextInt(4);
        let block = 1 + random.nextInt(40);
        let entries = new ListBuilder<Entry>();
        for (var id = 0; id < length; id += 1) {
          let category = when (shape) {
            0 -> random.nextInt(keyEnd);
            1 -> id;
            2 -> length - id;
            else -> id % block;
          };
          entries.add({ id, category });
        }
        let expected = referenceSort(entries);
        let minRunLength = minRunLengths[random.nextInt(minRunLengths.length)];
        new Powersorter<Entry>(compareCategory, minRunLength).sort(entries);
        assert(idsOf(entries) == idsOf(expected)) {
          "trial ${trial.toString()}: length ${length.toString()}, shape ${
            shape.toString()}, minRunLength ${minRunLength.toString()}"
        }
      }
    }

    let compareCategory(a: Entry, b: Entry): Int { a.category - b.category }

    let referenceSort(entries: Listed<Entry>): List<Entry> {
      var maxCategory = 0;
      for (var i = 0; i < entries.length; i += 1) {
        maxCategory = maxCategory.max(entries[i].category);
      }
      let sorted = new ListBuilder<Entry>();
      for (var category = 0; category <= maxCategory; category += 1) {
        for (var i = 0; i < entries.length; i += 1) {
          if (entries[i].category == category) {
            sorted.add(entries[i]);
          }
        }
      }
      sorted.toList()
    }

    let idsOf(entries: Listed<Entry>): String {
      entries.join(",") { it => it.id.toString() }
    }
