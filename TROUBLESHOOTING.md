# PakChain Aid - Troubleshooting Guide

## Quick Diagnostics

Before troubleshooting, check these basics:

1. **Is Node.js installed?**
   ```bash
   node --version
   npm --version
   ```
   Should show version numbers, not "command not found"

2. **Is MetaMask installed and visible?**
   - Check browser toolbar for MetaMask fox icon
   - If missing, install from https://metamask.io/

3. **Are dependencies installed?**
   ```bash
   npm list ethers @supabase/supabase-js
   ```
   Should show package versions, not errors

4. **Is dev server running?**
   ```bash
   npm run dev
   ```
   Should show "ready in XXX ms" and local URL

---

## Common Issues & Solutions

### 1. "MetaMask not installed" Error

**Where you see it:**
- Click "Connect Wallet" button
- Error alert shows

**Why it happens:**
- MetaMask extension not installed
- MetaMask disabled in browser
- Using browser that doesn't support MetaMask
- Browser cache needs clearing

**How to fix:**

Option A - Install MetaMask:
```
1. Go to https://metamask.io/download/
2. Select your browser (Chrome, Firefox, Edge, Brave)
3. Click "Install MetaMask for [Browser]"
4. Complete installation
5. Pin extension to toolbar (click puzzle piece icon)
6. Refresh application
```

Option B - Enable if already installed:
```
1. Check browser extensions (Chrome: chrome://extensions/)
2. Find MetaMask
3. Ensure "Enabled" toggle is ON
4. Refresh web page
```

Option C - Clear browser cache:
```
Windows/Linux: Ctrl + Shift + Delete
Mac: Cmd + Shift + Delete
Select "Cookies and cached images"
Check date range "All time"
Click "Clear data"
Refresh page
```

**Test it worked:**
- Reload page
- See MetaMask icon in toolbar
- Click "Connect Wallet"
- MetaMask popup appears

---

### 2. "You are on the wrong network" / Wrong Network Selected

**Where you see it:**
- After connecting wallet
- Try to make donation
- Error message appears

**Why it happens:**
- MetaMask connected to Mainnet (real ETH)
- Using Ethereum network instead of Sepolia
- Sepolia not added to MetaMask

**How to fix:**

**If Sepolia is in dropdown:**
```
1. Click MetaMask icon in browser
2. Click network dropdown (shows current network)
3. Find "Sepolia"
4. Click "Sepolia"
5. Wait for switch (takes 2 seconds)
6. Refresh web page
```

**If Sepolia is NOT in dropdown (must add):**
```
1. Click MetaMask icon
2. Click network dropdown
3. Click "Add Network"
4. Fill in these details:

   Network name: Sepolia Testnet
   RPC URL: https://sepolia.infura.io/v3/9aa3d95b3bc440fa88ea12eaa4456161
   Chain ID: 11155111
   Currency symbol: ETH
   Block explorer: https://sepolia.etherscan.io

5. Click "Save"
6. MetaMask automatically switches to Sepolia
7. Refresh web page
```

**Test it worked:**
- MetaMask dropdown shows "Sepolia"
- Try donation again
- Error should not appear

---

### 3. "Insufficient balance for gas" / "Insufficient funds"

**Where you see it:**
- Try to make donation
- MetaMask shows error
- Transaction fails

**Why it happens:**
- Account has no Sepolia ETH
- Account used funds for previous transactions
- Testnet ETH expired (old faucets)

**How to fix - Get Free Testnet ETH:**

**Best faucet (works reliably):**
```
1. Go to: https://www.alchemy.com/faucets/ethereum-sepolia
2. Make sure you're logged in (create account if needed)
3. Copy your MetaMask address:
   - Open MetaMask
   - Click account name at top
   - Click copy icon next to address
4. Paste address in faucet form
5. Click "Send me ETH"
6. Wait 30 seconds
7. Check MetaMask balance
8. Should show 0.5 ETH
```

**Alternative faucets (if Alchemy doesn't work):**
```
1. https://www.sepoliafaucet.com/ (Infura)
2. https://faucets.chain.link/ (Chainlink)
3. https://sepolia-faucet.pk910.de/ (pk910)

Same process: paste address, receive ETH
```

**After getting ETH:**
```
1. Wait 30-60 seconds for confirmation
2. Refresh MetaMask
3. Balance should update to 0.5 ETH
4. Try donation again
```

**How much do I need?**
- Small donation: 0.01 ETH minimum
- Gas fee: ~0.001 ETH
- Recommendation: Keep 0.1 ETH minimum

**Test it worked:**
- MetaMask shows ETH balance > 0
- Try donation
- Transaction processes without error

---

### 4. "npm: command not found" / Node.js Issues

**Where you see it:**
- Open terminal/command prompt
- Type `npm` or `node`
- Error shows

**Why it happens:**
- Node.js not installed
- Path not configured
- Terminal restarted after install

**How to fix:**

**Windows:**
```
1. Download Node.js from https://nodejs.org/
2. Run installer (.msi file)
3. Follow installation wizard
4. Choose "Add to PATH" (important!)
5. Restart terminal/command prompt
6. Verify: npm --version
```

**Mac:**
```
1. Download Node.js from https://nodejs.org/
2. Run installer (.dmg file)
3. Follow installation wizard
4. Verify in terminal: npm --version
```

**Linux:**
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nodejs npm

# Verify
npm --version
```

**Test it worked:**
```bash
npm --version
node --version
# Both should show version numbers like:
# npm: 9.x.x
# node: 18.x.x
```

---

### 5. "Cannot find module" or npm install errors

**Where you see it:**
- Run `npm install`
- Get error messages
- Dependencies not installing

**Why it happens:**
- Network connection interrupted
- npm cache corrupted
- Permission issues
- Disk full

**How to fix:**

**Option A - Clean install:**
```bash
# Remove old files
rm -rf node_modules
rm package-lock.json

# Clear npm cache
npm cache clean --force

# Reinstall
npm install

# Should take 1-2 minutes
# Shows "added 123 packages"
```

**Option B - Use different npm version:**
```bash
# Update npm
npm install -g npm@latest

# Try install again
npm install
```

**Option C - Check permissions (Mac/Linux):**
```bash
# May need sudo
sudo npm install

# Or fix npm permissions
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
```

**Test it worked:**
```bash
npm list ethers
# Should show: ethers@6.x.x
```

---

### 6. "npm run dev" doesn't start server

**Where you see it:**
- Run `npm run dev`
- Nothing happens or error shows
- No localhost URL

**Why it happens:**
- Port 5173 already in use
- Build process failed
- Missing dependencies
- Node version incompatible

**How to fix:**

**Option A - Different port:**
```bash
# Kill current process (Ctrl+C)
# Then run with different port
npm run dev -- --port 3000
# Access at http://localhost:3000
```

**Option B - Free up port 5173:**

Windows:
```
netstat -ano | findstr :5173
taskkill /PID [PID] /F
npm run dev
```

Mac/Linux:
```bash
lsof -ti:5173 | xargs kill -9
npm run dev
```

**Option C - Rebuild everything:**
```bash
rm -rf node_modules dist
npm cache clean --force
npm install
npm run build
npm run dev
```

**Test it worked:**
```
Terminal shows:
✓ X modules transformed
➜  Local:   http://localhost:5173/
➜  press h to show help
```

---

### 7. Donation transaction fails in MetaMask

**Where you see it:**
- Open donation modal
- Click "Confirm Donation"
- MetaMask shows error
- Transaction fails or reverts

**Why it happens:**
- Contract address not set in App.tsx
- Contract address wrong
- Not enough gas
- Contract not deployed yet

**How to fix:**

**Step 1 - Verify contract deployed:**
```
1. Go to https://sepolia.etherscan.io/
2. Search for your contract address
3. Should show contract code
4. If not found, contract not deployed
```

**Step 2 - Update contract address in app:**
```
1. Open src/App.tsx
2. Find: const DONATION_CONTRACT_ADDRESS = '0x0000...'
3. Replace with your actual contract address
4. Save (Ctrl+S)
5. Refresh browser (Ctrl+R or Cmd+R)
```

**Step 3 - Verify you're on right network:**
```
1. MetaMask dropdown should show "Sepolia"
2. App should show Sepolia network
3. Contract must be on same network
```

**Step 4 - Retry donation:**
```
1. Refresh page
2. Try donation again
3. Should work now
```

**If still fails:**
```
1. Check browser console (F12)
2. Look for error messages
3. Take screenshot
4. Try with smaller amount (0.001 ETH)
```

**Test it worked:**
- Modal shows success
- Transaction hash appears
- Can click Etherscan link

---

### 8. Database/Supabase Connection Issues

**Where you see it:**
- Campaigns don't load
- Dashboard empty
- "Could not fetch" error

**Why it happens:**
- .env credentials wrong
- Supabase database offline
- Network connection issue
- Wrong database

**How to fix:**

**Step 1 - Verify .env file:**
```
1. Open .env in root directory
2. Check VITE_SUPABASE_URL exists (starts with https://)
3. Check VITE_SUPABASE_ANON_KEY exists (long string)
4. Both should NOT be empty
```

**Step 2 - Check Supabase status:**
```
1. Go to https://supabase.com/
2. Log into your account
3. Open your project
4. Check if database shows "running"
5. Look for any red error messages
```

**Step 3 - Restart dev server:**
```bash
# Stop server (Ctrl+C)
# Then restart
npm run dev
```

**Step 4 - Clear browser cache:**
```
Browser menu → Settings → Clear browsing data
Select "Cookies and cached files"
Select "All time"
Click "Clear"
Refresh page
```

**Step 5 - Check network in browser:**
```
1. Open browser dev tools (F12)
2. Go to "Network" tab
3. Try loading campaigns
4. Look for red X next to supabase requests
5. Click failed request to see error
```

**Test it worked:**
- Campaigns page loads
- Dashboard shows data
- No console errors

---

### 9. Campaign Images Don't Load

**Where you see it:**
- Campaign cards show placeholder
- Gradient color instead of image
- Error in console

**Why it happens:**
- Image URL not valid
- Image URL not from web
- CORS blocking image
- Supabase URL incorrect

**How to fix:**

**Use Pexels for free images:**
```
1. Go to https://www.pexels.com/
2. Search for image (e.g., "education")
3. Click image
4. Right-click "Download"
5. Copy direct link (ends with .jpg)
6. Use as image_url in campaign
```

**Verify image URL works:**
```
1. Paste URL in browser address bar
2. Image should load
3. If not, URL is invalid
4. Find different image
```

**Add campaign with image:**
```
1. Go to Supabase dashboard
2. Open campaigns table
3. Find campaign row
4. Click image_url cell
5. Paste image URL
6. Click save
7. Refresh app
```

**Test it worked:**
- Campaign card shows image
- No broken image icon
- Console has no errors

---

### 10. "Failed to parse JSON" or API Errors

**Where you see it:**
- Dashboard shows error
- Chatbot doesn't respond
- Table data missing

**Why it happens:**
- API returning invalid data
- Supabase timeout
- Network interruption
- Malformed data in database

**How to fix:**

**Check Supabase data:**
```
1. Go to https://supabase.com/
2. Log in to your project
3. Open "donations" table
4. Check data format
5. Delete any corrupt rows
6. Verify all fields have values
```

**Restart everything:**
```bash
# Stop dev server (Ctrl+C)
npm run dev
```

**Check console for errors:**
```
1. Open browser dev tools (F12)
2. Go to "Console" tab
3. Look for red error messages
4. Take screenshot of error
5. Search error text for solutions
```

**Clear browser cache:**
```
Ctrl+Shift+Delete (or Cmd+Shift+Delete on Mac)
Select "Cookies and cached images"
"All time"
"Clear"
Refresh page
```

**Test it worked:**
- Dashboard loads without errors
- Data appears in tables
- Console shows no red errors

---

### 11. MetaMask Connected But Wrong Address Shows

**Where you see it:**
- Navigation shows wrong wallet address
- Wrong account in top-right

**Why it happens:**
- Multiple MetaMask accounts
- Account not selected
- Wrong account selected
- Browser cache

**How to fix:**

**Switch accounts in MetaMask:**
```
1. Click MetaMask icon
2. Click account selector (circle icon)
3. Select your correct account
4. Page automatically updates
5. Should show correct address
```

**Verify correct account:**
```
1. Click MetaMask
2. See "Account 1", "Account 2", etc
3. Check which one has ETH balance
4. Select that one
5. Copy address if needed
```

**Test it worked:**
- Navigation shows your wallet address
- Matches MetaMask selected account
- Try donation
- Uses correct account

---

### 12. Chatbot Not Responding

**Where you see it:**
- Click chat bubble
- Type message
- No response

**Why it happens:**
- JavaScript error
- Component not loading
- Browser console error

**How to fix:**

**Check console for errors:**
```
1. Open dev tools (F12)
2. Go to "Console" tab
3. Look for red errors
4. Note any error messages
```

**Force reload component:**
```
1. Close chatbot (X button)
2. Refresh page (Ctrl+R)
3. Open chatbot again (bottom right)
```

**Try different message:**
```
If specific message fails:
1. Try simple message: "Hi"
2. Try question: "Hello?"
3. Check if any message works
4. If any work, issue is with specific questions
```

**Restart dev server:**
```bash
# Stop (Ctrl+C)
npm run dev
# Try chatbot again
```

**Test it worked:**
- Chat bubble opens
- Type message works
- Response appears
- Can see all messages

---

### 13. "Wallet address not connected" When Trying to Donate

**Where you see it:**
- Click "Donate Now"
- Alert says "Please connect your wallet first"

**Why it happens:**
- MetaMask connected but app doesn't recognize it
- Connection lost
- Page needs refresh after wallet connection

**How to fix:**

**Reconnect wallet:**
```
1. Click "Connect Wallet" button
2. MetaMask popup appears
3. Select account
4. Click "Connect"
5. Confirm in MetaMask
```

**Refresh after connecting:**
```
1. Connect wallet (see popup succeed)
2. Press F5 or Ctrl+R to refresh
3. Wait for page to fully load
4. Try donation again
```

**Check MetaMask is connected:**
```
1. Open MetaMask
2. Look for connected site indicator (dot/circle)
3. If no indicator, click connect in extension
4. Refresh web page
5. Try again
```

**Test it worked:**
- "Connect Wallet" button gone
- Shows wallet address in top-right
- Click "Donate" opens modal without error

---

### 14. Build Process Errors (`npm run build`)

**Where you see it:**
- Run `npm run build`
- Get error messages
- Build fails

**Why it happens:**
- TypeScript type errors
- Missing files
- Invalid imports
- Syntax errors

**How to fix:**

**Read the error message:**
```
Error shows:
- File path: src/components/Hero.tsx
- Line number: 45
- Error: Property 'X' does not exist

Fix the specific issue, then rebuild
```

**Common TypeScript errors:**

Missing import:
```typescript
// Error: 'Campaign' is not defined
// Fix: Add import
import { Campaign } from '../lib/supabase';
```

Type mismatch:
```typescript
// Error: Type 'string | null' is not assignable to 'string'
// Fix: Add type check
if (value !== null) { use(value); }
```

Unknown property:
```typescript
// Error: Property 'unknown_prop' does not exist
// Remove the invalid property or check the type definition
```

**Quick rebuild:**
```bash
# Stop dev server (Ctrl+C)
npm run build
# Should complete without errors
# Shows file sizes in dist/
```

**Rebuild from scratch:**
```bash
rm -rf dist node_modules
npm cache clean --force
npm install
npm run build
```

**Test it worked:**
```
Build output shows:
✓ X modules transformed
dist/index.html X.XX KiB
dist/assets/index-abc.js X.XX KiB
dist/assets/index-def.css X.XX KiB
```

---

## Getting Help

### Check These Resources

1. **Error Message Online Search**
   - Copy exact error text
   - Search Google: "[error text]"
   - Look for StackOverflow answers

2. **Library Documentation**
   - ethers.js: https://docs.ethers.org/
   - Supabase: https://supabase.com/docs
   - React: https://react.dev/

3. **Blockchain Debugging**
   - View transaction on Etherscan
   - Copy transaction hash
   - Paste in https://sepolia.etherscan.io/
   - See detailed status

4. **Console Logs**
   - Right-click → Inspect → Console tab
   - Look for red error messages
   - Take screenshot
   - Search error online

### Enable Debug Mode

Add to App.tsx for more logging:
```typescript
useEffect(() => {
  console.log('Wallet:', walletAddress);
  console.log('Network:', isCorrectNetwork);
  console.log('Campaign:', selectedCampaign);
}, [walletAddress, isCorrectNetwork, selectedCampaign]);
```

Then check console (F12) for detailed logs.

---

**Last Updated:** November 2024
**Status:** Comprehensive Troubleshooting
**Version:** 1.0
