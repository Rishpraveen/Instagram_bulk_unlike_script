<div align="center">

# Instagram Bulk Unlike

Clear out your old Instagram likes from the browser console.<br/>
No install, no extension, no password needed.

[Get started](#get-started) · [Limits](#limits) · [Troubleshooting](#troubleshooting)

</div>

> [!WARNING]
> Automating Instagram breaks its Terms of Service and can get your account restricted or banned. No script is undetectable. This one keeps its pace low to reduce the risk, but cannot remove it.

## Get started

You need a desktop browser, with Instagram logged in and set to **English**.

1. **Open your likes.** Go to [Your activity → Likes](https://www.instagram.com/your_activity/interactions/likes/) and wait for the **Select** button to appear.

2. **Open the console.** Press `F12` (Mac: `Cmd + Option + J` in Chrome) and choose the **Console** tab.

3. **Allow pasting.** Click the empty line next to `>` at the bottom. Type this by hand, then press `Enter`:

   ```
   allow pasting
   ```

   A red `SyntaxError` here is fine.

4. **Copy the script.** Open [`script`](script) and click **Copy raw file** at the top right of the code.

5. **Run it.** Back in the console, click next to `>`, press `Ctrl + V` (Mac: `Cmd + V`), then `Enter`.

It is working when you see:

```
ℹ️ Starting. Limits: 300/hour, 1000/day, 45 min/session. Type stopUnlike() to stop.
ℹ️ Selecting 27 item(s)...
```

Keep the tab open and visible while it runs.

> [!CAUTION]
> Code pasted into the console can control your account. Only paste code you have read or trust.

## Commands

Type these in the console once the script has started.

| Command | What it does |
| --- | --- |
| `stopUnlike()` | Stops the run |
| `unlikeStats()` | Shows how many you have unliked today and in the last hour |

## Limits

| | Default |
| --- | --- |
| Per hour | 300 |
| Per day | 1000 |
| Longest run | 45 minutes |
| Wait between runs | 60 minutes |

The counts are saved in your browser, so reloading the page does not reset them. If Instagram shows a block message, the script pauses for about 15 minutes. After a second one, it stops and will not start again for 24 hours.

You can change these values under `CONFIG` at the top of the script. Raising them makes a block more likely, so if you have thousands of likes, spread them over several days.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Nothing happens when you paste | Type `allow pasting` by hand first (step 3) |
| Red `WebSocket connection failed` errors | These come from Instagram, not the script, and can be ignored if the page loads. Click 🚫 to clear the console |
| `'Select' button not found` | Check that you are on the Likes page and Instagram is in English |
| The Likes page keeps loading or crashes partway | Your count is saved. Wait at least an hour, reload, check that your likes load, then paste the script again. If it happens again, leave it until the next day |
| `Cooldown active` or `Limit reached` | Wait, then run it again |
| `Too many consecutive errors` | Reload and try again. If it keeps happening, Instagram may have changed its page |
| "Try again later" from Instagram | Stop and wait at least 24 hours |

Still stuck? [Open an issue](https://github.com/Rishpraveen/Instagram_bulk_unlike_script/issues) with the console messages and remove any personal details first.

## License

[MIT](LICENSE). Provided as is, without warranty. Not affiliated with Instagram or Meta.
