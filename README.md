# Instagram Bulk Unlike Script

> **⚠️ DISCLAIMER**: This script is provided for educational purposes only. Using automated tools on Instagram violates their Terms of Service and may result in account suspension, rate limiting, or permanent ban. Use at your own risk.

## 📋 Overview

An advanced browser-based JavaScript automation script that enables bulk unliking of Instagram posts with sophisticated anti-detection mechanisms. The script simulates human behavior patterns through randomized timing, varied interaction patterns, and intelligent break systems.

## ✨ Features

### 🎯 Core Functionality
- **Bulk Unlike Operations** - Automatically unlikes Instagram posts in configurable batches
- **Smart Batch Processing** - Handles 45-75 items per batch with occasional smaller batches (20-40)
- **Infinite Scroll Support** - Automatically loads more content as needed
- **Progress Tracking** - Real-time console logging with timestamps and statistics

### 🛡️ Account Safety (what actually matters)
No browser script is undetectable: synthetic clicks are flagged `isTrusted=false`, and Instagram measures your unlike **rate** on its servers. The script therefore focuses on staying under rate limits and backing off fast:

- **Persistent limits** (stored in `localStorage`, so reloading or re-pasting does not reset them):
  - 300 unlikes per rolling hour
  - 1000 unlikes per day
  - 45 minutes max per run, then a 60-minute cooldown before the next run
- **Accurate counting** – only batches whose confirmation succeeded are counted
- **Block detection** – checks dialogs/toasts (not post captions) after *every* batch for messages like "Try again later" or "Action blocked", and for checkpoint/login redirects
- **Exponential back-off** – pauses 15 min, then 30 min; after 2 block signals the run stops and the script refuses to run for 24 hours
- **Graceful errors** – retries with a growing pause; stops after 4 errors in a row (usually means Instagram changed its layout)

### 🎲 Human-like Pacing
- Log-normal (right-skewed) delays instead of uniform random ranges
- Small batches: 15–35 items, sometimes 5–14
- Full pointer/mouse event sequence (hover → press → release → click) at a random point inside the element
- Short (20–60 s) and long (2–6 min) breaks, occasional browsing pauses

## 🚀 Installation & Usage

### Prerequisites
- Modern web browser (Chrome, Firefox, Edge, Brave)
- Active Instagram account
- Access to browser Developer Console

### Step-by-Step Guide
after logging in 
1. **Navigate to Instagram**
   ```
   https://www.instagram.com/your_activity/interactions/likes/
   ```
   Or navigate to any page showing posts you've liked

2. **Open Developer Console**
   - Windows/Linux: `F12` or `Ctrl + Shift + J`
   - Mac: `Cmd + Option + J`
   - Or right-click → "Inspect" → "Console" tab

3. **Bypass Self-XSS Warning**
   - Instagram displays a security warning
   - If required, type: `allow pasting` (follow on-screen instructions)
   - This is a security feature to prevent account hijacking

4. **Copy and Paste Script**
   - Copy the entire contents of the `script` file
   - Paste into the console
   - Press `Enter` to execute

5. **Monitor Execution**
   - Watch console logs for progress
   - Script shows batch count, items unliked, and break notifications
   - Stop anytime by typing `stopUnlike()` in the console (or reload the page)
   - Type `unlikeStats()` to see today's and the last hour's usage

### Expected Output

```
[6:30:45 PM] ℹ️ Starting. Limits: 300/hour, 1000/day, 45 min/session. Type stopUnlike() to stop.
[6:30:48 PM] ℹ️ Selecting 27 item(s)...
[6:31:20 PM] 📊 Batch 1: unliked 27 | session 27 | today 27/1000 | hour 27/300
[6:31:34 PM] ℹ️ Short break: 41s
```

## ⚙️ Configuration

Edit the `CONFIG` object at the top of the script. The defaults are deliberately conservative. Raising `limits.perHour` / `limits.perDay` is the single biggest way to increase the risk of an action block.

```javascript
limits: {
    perHour: 300,
    perDay: 1000,
    maxSessionMinutes: 45,
    sessionCooldownMinutes: 60
}
```

If you have thousands of likes, spread the work over several days instead of raising the limits.

To reset the stored counters (not recommended), run `localStorage.removeItem("igBulkUnlike:v2")`.

## 🛠️ Technical Details

### Architecture

```
┌─────────────────────────────────────────┐
│         Main Execution Loop             │
│  ┌───────────────────────────────────┐  │
│  │  1. Check Safety Limits           │  │
│  │  2. Detect Blocks                 │  │
│  │  3. Click "Select" Button         │  │
│  │  4. Select Checkboxes (Batch)     │  │
│  │  5. Click "Unlike" + Confirm      │  │
│  │  6. Wait & Take Random Breaks     │  │
│  │  7. Simulate Human Behavior       │  │
│  └───────────────────────────────────┘  │
│              ↓                          │
│    Repeat Until Limit or Completion     │
└─────────────────────────────────────────┘
```

### Key Functions

| Function | Purpose |
|----------|---------|
| `run()` | Main loop: limits, back-off, error handling |
| `runBatch()` | Select → tick checkboxes → Unlike → confirm |
| `detectBlock()` | Looks for block messages in dialogs/toasts |
| `usage()` / `recordUnlikes()` | Persistent hourly/daily counters |
| `clickElement()` | Pointer/mouse event sequence + click |
| `humanMs()` | Log-normal delay generator |

## ⚠️ Risks & Limitations

### Instagram Detection Risks

1. **Rate Limiting** - Instagram may temporarily block actions
2. **Account Flagging** - Repeated automation may flag your account
3. **Shadowban** - Reduced visibility of your content
4. **Temporary Block** - 24-48 hour action blocks
5. **Permanent Ban** - Severe violations may result in permanent suspension

### Known Limitations

- **Not undetectable** - Low volume reduces risk but cannot remove it
- **Browser Tab Must Stay Open** - Closing tab stops execution
- **No Multi-Account Support** - Works on one account at a time
- **Desktop Only** - Not designed for mobile browsers

### What This Script Cannot Do

❌ Unlike posts you didn't like yourself  
❌ Bypass Instagram's security completely  
❌ Guarantee zero detection  
❌ Work on private/restricted accounts  
❌ Run on Instagram mobile app  

## 🔧 Troubleshooting

### Common Issues

**"Select button not found"**
- Solution: Ensure you're on the Instagram liked posts page
- Navigate to: Profile → Menu (☰) → Saved → All Posts

**"Element not found within timeout"**
- Solution: Slow internet connection - increase timeout values
- Check if Instagram UI changed (script may need updates)

**Script stops immediately**
- Solution: Check if you've hit daily limits
- Review console for error messages
- Verify you're on instagram.com domain

**Instagram shows "Try again later"**
- Solution: You've been rate limited - wait 6-24 hours
- Reduce batch sizes and increase delays
- Take longer breaks between sessions

**Console won't allow pasting**
- Solution: Type `allow pasting` when prompted
- This is a browser security feature

### Debug Mode

Enable verbose logging by adding to the top of script:

```javascript
const DEBUG = true;

// Then add throughout script:
if (DEBUG) console.log('Debug: checkpoint name', variable);
```

## 🤝 Contributing

Contributions are welcome! Areas for improvement:

- [ ] Better block detection algorithms
- [ ] Resume capability after interruption
- [ ] Multi-account queue support
- [ ] GUI configuration panel
- [ ] Export/import configuration presets
- [ ] Advanced statistics and analytics
- [ ] Browser extension version
- [ ] Notification system for completion

### Development Guidelines

1. Maintain anti-detection features
2. Add comments for complex logic
3. Test thoroughly before submitting
4. Update README with new features
5. Follow existing code style

## 📜 License

This project is provided **AS-IS** for educational purposes only.

**NO WARRANTY** - The authors are not responsible for:
- Account suspensions or bans
- Data loss or corruption
- Any consequences of using this tool
- Instagram Terms of Service violations

By using this script, you acknowledge that you:
- Understand the risks involved
- Take full responsibility for your actions
- Will not hold the authors liable for any outcomes

## 🔗 Related Resources

- [Instagram Terms of Service](https://help.instagram.com/581066165581870)
- [Instagram Community Guidelines](https://help.instagram.com/477434105621119)
- [Self-XSS Warning Explanation](https://www.facebook.com/selfxss)
- [Instagram API Documentation](https://developers.facebook.com/docs/instagram-platform/)

## 📧 Support

**Issues & Questions:**
- Open an issue on GitHub
- Check existing issues first
- Provide console error logs
- Describe expected vs actual behavior

**Security Concerns:**
- Report via GitHub Security Advisories
- Do not post security vulnerabilities publicly

---

**Remember:** This tool violates Instagram's Terms of Service. Use responsibly and at your own risk. The safest option is always to manually manage your liked posts through Instagram's official interface.

**Last Updated:** November 2025  
**Version:** 2.0 (Enhanced Anti-Detection)
