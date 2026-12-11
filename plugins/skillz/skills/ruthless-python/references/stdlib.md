# Check the standard library first

Before writing a parser, utility or dependency proposal, check the supported
Python version and the surrounding module. Prefer an existing project abstraction
when it owns validation, I/O or domain rules.

| Task                                  | Reach for                                     | Watch for                                                                                                                    |
| ------------------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Change a URL                          | `urllib.parse`                                | Split components, quote individual path segments and encode query pairs. Preserve repeated keys, blank values and fragments. |
| Combine filesystem paths              | `pathlib`                                     | Path operations and disk I/O differ. Keep blocking reads off the event loop.                                                 |
| Represent an instant or interval      | `datetime`, `zoneinfo`, `timedelta`           | Keep instants timezone-aware and durations explicit.                                                                         |
| Group, count or queue items           | `collections.defaultdict`, `Counter`, `deque` | Don't group an unbounded stream in memory.                                                                                   |
| Compose lazy transformations          | `itertools`, `functools`                      | Use an ordinary loop when it makes control flow clearer.                                                                     |
| Represent exact decimal values        | `decimal.Decimal`                             | Start from decimal strings, not binary floats.                                                                               |
| Generate tokens or compare signatures | `secrets`, `hmac.compare_digest`              | Keep the project's established validation and authentication flow.                                                           |

Standard-library first doesn't mean standard-library only. Keep Pydantic for
typed boundaries. Reuse the project's async client rather than introducing a
blocking one, and test the edge cases that motivated the choice.
