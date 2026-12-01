# org/dragonrider/runeward/test/wholeclass

`@Flip` on the whole interface rather than on methods.

## Files
- `WholeClassFlipping.java`: interface with `@Flip(name="language-french", alterBean="whole.french")`.
- `WholeClassFlippingEnglish.java` (`@Component("whole.english")`), `WholeClassFlippingFrench.java` (`@Component("whole.french")`).
- `WholeClassFlippingTest.java`: Spring runner test on `applicationContext-dragonrider-runeward-test.xml`.
- `package-info.java`: package docs.
