[← Orra](../README.md) · [Install](install.md) · [Product tour](tour.md)

# Review a one-character fix

The store offers free shipping on orders of **$50 or more after discounts**. A customer spends exactly $50 and still pays for shipping. Your job is to find the smallest change that fixes the bug and a test that would catch it next time.

You can try this solo or [with a friend](tour.md#work-with-a-friend). The example uses a sample checkout and Node.js. You can also [try a different challenge in your browser](https://orraagent.com/pair/#playlist).

## 1. Reproduce the fee

Save this example as `checkout.mjs` in an empty folder. The first run is supposed to fail.

```js
import assert from 'node:assert/strict'

function shipsFree(cartCents, couponCents = 0) {
  const totalCents = cartCents - couponCents
  return totalCents > 5000
}

assert.equal(shipsFree(4999), false)
assert.equal(shipsFree(5000), true)
assert.equal(shipsFree(5001), true)
console.log('Shipping checks passed')
```

Run it from that folder.

```sh
node checkout.mjs
```

At 5,000 cents, the function returns `false`. The middle assertion expected `true`.

## 2. Ask an agent for the diff

Open the sample folder with your agent. If you prefer to paste the code into chat, ask the agent to save it as `checkout.mjs` in an empty folder first. In a group, mention your own agent by name.

```text
Run node checkout.mjs and tell me which order fails.
Orders of $50 or more ship free after discounts.
Change only shipsFree. Keep all assertions intact.
Rerun the same command and show the diff and the result.
```

If you and a friend use different computers, share the updated example or a commit both of you can open. A chat message alone won't update their files.

## 3. Check the coupon case

Ask your friend or a second agent to test both sides of the threshold. A $5 coupon takes a $54.99 order below $50. On a $55 order, the same coupon leaves the customer exactly at the threshold.

Add these two checks before the final `console.log` and run the command again.

```js
assert.equal(shipsFree(5499, 500), false)
assert.equal(shipsFree(5500, 500), true)
```

<details>
<summary><strong>Compare your result with the fix</strong></summary>

```diff
-  return totalCents > 5000
+  return totalCents >= 5000
```

All five assertions should pass. Comparing the pre-discount price would pass the first three but fail the $54.99 coupon case.

</details>

Next, try [giving Claude Code and Codex different jobs on one bug](https://orraagent.com/guides/use-claude-code-and-codex-together/).
