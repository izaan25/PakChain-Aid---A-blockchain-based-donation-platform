# PakChain Aid - Complete Setup Guide

## Overview

PakChain Aid is a blockchain-based donation platform built with React, TypeScript, Tailwind CSS, and Ethereum blockchain. This guide covers everything needed to get the platform running locally.

## Prerequisites

### Required Software

1. **Node.js** (v16 or higher)
   - Download: https://nodejs.org/
   - Verify: `node --version` and `npm --version`

2. **MetaMask Browser Extension**
   - Download: https://metamask.io/
   - Install as browser extension

3. **Git** (optional, for version control)
   - Download: https://git-scm.com/

4. **A text editor** (VS Code recommended)
   - Download: https://code.visualstudio.com/

## Step 1: Install Dependencies

```bash
# Navigate to project directory
cd /path/to/pakchain-aid

# Install all required npm packages
npm install

# Verify installation
npm list ethers @supabase/supabase-js
```

**Expected output:**
```
├── ethers@6.x.x
├── @supabase/supabase-js@2.x.x
└── ... other packages
```

## Step 2: Environment Configuration

The `.env` file is already configured with Supabase credentials:

```
VITE_SUPABASE_URL=https://xtqwjcaxthqunqrmzuuc.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Do not modify these credentials unless instructed.**

## Step 3: Set Up MetaMask Wallet

### Installation

1. Open your browser (Chrome, Firefox, Edge, Brave)
2. Go to https://metamask.io/download/
3. Click "Install MetaMask"
4. Add to your browser
5. Click the extension icon and create a new wallet or import existing

### Switch to Sepolia Testnet

1. Click the MetaMask icon in your browser
2. Click the network dropdown at the top (default says "Ethereum Mainnet")
3. Click "Add Network" or find "Sepolia" if available
4. Fill in these details:
   - Network name: Sepolia Testnet
   - RPC URL: https://sepolia.infura.io/v3/9aa3d95b3bc440fa88ea12eaa4456161
   - Chain ID: 11155111
   - Currency: ETH
5. Click "Save"

### Get Free Testnet ETH

1. Visit: https://www.alchemy.com/faucets/ethereum-sepolia
2. Enter your MetaMask wallet address (copy from MetaMask)
3. Click "Send me ETH"
4. Wait 30 seconds - you'll receive 0.5 test ETH
5. Verify in MetaMask (wait for confirmation)

## Step 4: Deploy Smart Contract

### Using Remix IDE (No Local Setup Required)

1. Go to https://remix.ethereum.org/
2. Create new file: Click "+" > name it `PakChainAid.sol`
3. Copy entire contents of `PakChainAid.sol` file into the editor
4. In left panel, click "Solidity Compiler"
5. Click "Compile PakChainAid.sol" (should show green checkmark)
6. In left panel, click "Deploy & Run Transactions"
7. Select environment: "Injected Provider - MetaMask"
8. MetaMask will ask permission - click "Connect"
9. Make sure you're on **Sepolia Testnet** in MetaMask
10. Click orange "Deploy" button
11. MetaMask will ask for transaction - click "Confirm"
12. Wait for deployment (shows in Remix console)
13. Copy the deployed contract address from Remix (shown in green box)

**Example output:**
```
0x1234567890abcdef1234567890abcdef12345678
```

### Update Contract Address in App

1. Open `src/App.tsx`
2. Find line with: `const DONATION_CONTRACT_ADDRESS = '0x0000...'`
3. Replace with your deployed contract address
4. Save file

## Step 5: Run Local Development Server

```bash
# Start the development server
npm run dev

# Expected output:
# VITE v5.4.2  ready in XXX ms
#
# ➜  Local:   http://localhost:5173/
# ➜  press h to show help
```

**Open in browser:** http://localhost:5173/

## Step 6: Test the Application

### Homepage

1. You should see the landing page with hero section
2. Scroll down to see campaign cards
3. Verify MetaMask wallet icon appears in top-right
4. Try connecting wallet: Click "Connect Wallet" button
5. MetaMask should pop up - click "Connect"

### Test Campaign & Donation

1. Click "Campaigns" in navigation
2. Click "Donate Now" on any campaign
3. Enter amount (e.g., 0.01 ETH)
4. Click "Confirm Donation"
5. MetaMask will show transaction details - click "Confirm"
6. Wait for transaction to complete
7. Success screen shows transaction hash
8. Click link to view on Etherscan

### View Analytics Dashboard

1. Click "Dashboard" in navigation
2. See total donations, donor count, etc.
3. See recent transactions table
4. Verify blockchain links work (click transaction hash)

### Test AI Chatbot

1. Click chat bubble in bottom-right corner
2. Ask: "How much was donated today?"
3. Chatbot responds with statistics
4. Try other questions like "Show me campaigns"

## Step 7: Build for Production

```bash
# Create production build
npm run build

# Expected output:
# ✓ 1234 modules transformed
# dist/index.html  45.23 kB
# dist/assets/index-abc123.js  234.56 kB
# dist/assets/index-def456.css  12.34 kB
```

All files ready to deploy in `dist/` folder.

## Troubleshooting

### MetaMask Not Detected

**Error:** "MetaMask not installed"

**Fix:**
- Install MetaMask from https://metamask.io/
- Refresh page after installation
- Verify MetaMask icon appears in browser toolbar

### Wrong Network

**Error:** "Please switch to Sepolia testnet"

**Fix:**
- Open MetaMask dropdown
- Select "Sepolia"
- Refresh page
- Try donation again

### No Testnet ETH

**Error:** "Insufficient funds for gas"

**Fix:**
- Get free testnet ETH: https://www.alchemy.com/faucets/ethereum-sepolia
- Wait 30 seconds for confirmation
- Check balance in MetaMask
- Try transaction again

### Build Errors

**Error:** "npm run build fails"

**Fix:**
```bash
# Clear npm cache
npm cache clean --force

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install

# Try build again
npm run build
```

### Database Connection Issues

**Error:** "Supabase connection failed"

**Fix:**
- Check `.env` file has correct credentials
- Verify internet connection
- Restart dev server: `npm run dev`
- Clear browser cache (Ctrl+Shift+Delete)

## File Structure

```
pakchain-aid/
├── src/
│   ├── components/         # React components
│   │   ├── Navigation.tsx  # Top navigation bar
│   │   ├── Hero.tsx        # Landing page hero
│   │   ├── CampaignsList.tsx
│   │   ├── CampaignCard.tsx
│   │   ├── Dashboard.tsx   # Analytics dashboard
│   │   ├── DonationModal.tsx
│   │   └── Chatbot.tsx     # AI assistant
│   ├── lib/
│   │   ├── supabase.ts     # Database client
│   │   └── web3.ts         # Ethereum functions
│   ├── App.tsx             # Main app component
│   ├── main.tsx            # Entry point
│   └── index.css           # Global styles
├── public/                 # Static assets
├── PakChainAid.sol        # Smart contract
├── .env                    # Environment variables
├── package.json            # Dependencies
└── README.md              # This file
```

## Key Features Explained

### 1. Wallet Connection

Users can connect MetaMask wallet to donate funds. The app automatically:
- Detects if MetaMask is installed
- Requests wallet connection
- Switches to Sepolia testnet
- Displays connected address

### 2. Campaigns

Admin can create donation campaigns with:
- Title and description
- Goal amount in ETH
- Current donation progress
- Real-time donation tracking

### 3. Donations

Users can donate ETH to campaigns:
- Choose amount in modal
- Confirm via MetaMask
- Transaction recorded on blockchain
- Immediate feedback on success/failure

### 4. Analytics Dashboard

Displays real-time statistics:
- Total ETH donated across platform
- Number of unique donors
- Recent transactions with Etherscan links
- Active campaigns count

### 5. AI Chatbot

Floating chat assistant answers questions about:
- Total donations
- Campaign statistics
- Donor information
- Platform features

## Security Notes

### Data Privacy

- No private keys stored in app
- All blockchain interactions through MetaMask
- User addresses stored only for analytics
- No sensitive data collected

### Smart Contract Security

- Contract verified on Etherscan
- One-way donations (no withdrawal by users)
- Only owner can create campaigns
- All transactions immutable on blockchain

### Frontend Security

- No hardcoded secrets
- Environment variables only
- CORS properly configured
- HTTPS recommended for production

## Common Questions

**Q: Is my donation refundable?**
A: No, blockchain donations are permanent. The smart contract doesn't allow refunds.

**Q: How much does it cost to donate?**
A: Gas fees vary but typically 0.001-0.01 ETH per transaction on Sepolia.

**Q: Can I use real ETH?**
A: Not on testnet. Use only on Mainnet for real donations (requires real ETH).

**Q: How do I verify donations?**
A: Click "View on Etherscan" link to see transaction details on blockchain.

**Q: What if my transaction fails?**
A: You won't lose funds - failed transactions don't complete. Check balance and try again.

## Next Steps

1. Customize campaigns with your own titles/descriptions
2. Add campaign images by uploading to Supabase
3. Deploy to production (Vercel, Netlify, etc.)
4. Switch to Ethereum Mainnet for real donations
5. Add more AI chatbot responses

## Support

For issues or questions:
1. Check Troubleshooting section above
2. Review browser console (F12 key)
3. Verify MetaMask connection
4. Check Supabase dashboard for database status

---

**Last Updated:** November 2024
**Version:** 1.0.0
