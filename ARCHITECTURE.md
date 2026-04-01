# PakChain Aid - Technical Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Web Browser                              │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  React + TypeScript Application (Vite)                  │ │
│  │                                                          │ │
│  │  ┌──────────────────────────────────────────────────┐   │ │
│  │  │  Pages:                                          │   │ │
│  │  │  - Landing Page (Hero Section)                  │   │ │
│  │  │  - Campaigns List                               │   │ │
│  │  │  - Analytics Dashboard                          │   │ │
│  │  │  - Donation Modal                               │   │ │
│  │  │  - AI Chatbot                                   │   │ │
│  │  └──────────────────────────────────────────────────┘   │ │
│  │                                                          │ │
│  │  ┌──────────────────────────────────────────────────┐   │ │
│  │  │  Libraries:                                      │   │ │
│  │  │  - ethers.js (Ethereum interaction)             │   │ │
│  │  │  - @supabase/supabase-js (Database)             │   │ │
│  │  │  - Tailwind CSS (Styling)                       │   │ │
│  │  │  - Lucide React (Icons)                         │   │ │
│  │  └──────────────────────────────────────────────────┘   │ │
│  └─────────────────────────────────────────────────────────┘ │
│                          │                                     │
│                          ├──► MetaMask Plugin                  │
│                          │     (Wallet Connection)             │
│                          │                                     │
│                          ├──► Supabase API                     │
│                          │     (Database)                      │
│                          │                                     │
│                          └──► Ethereum RPC Node                │
│                                (Blockchain)                    │
└─────────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
    ┌─────────┐         ┌──────────┐        ┌──────────────┐
    │MetaMask │         │Supabase  │        │Sepolia ETH   │
    │Wallet   │         │Database  │        │Blockchain    │
    └─────────┘         └──────────┘        └──────────────┘
```

## Component Hierarchy

```
App
├── Navigation
│   └── Wallet Connection Status
├── Hero Section
│   └── Call-to-Action Buttons
├── CampaignsList
│   └── CampaignCard (repeating)
│       ├── Image/Placeholder
│       ├── Progress Bar
│       ├── Donate Button
│       └── Campaign Info
├── Dashboard
│   ├── Stats Cards (4)
│   └── Recent Donations Table
├── DonationModal
│   ├── Amount Input
│   ├── Quick Amount Buttons
│   └── Confirm Button
├── Chatbot
│   ├── Message List
│   ├── Input Field
│   └── Send Button
└── Footer
```

## Data Flow

### 1. Wallet Connection Flow

```
User clicks "Connect Wallet"
         │
         ▼
App requests account from MetaMask
         │
         ▼
User approves in MetaMask
         │
         ▼
App receives wallet address
         │
         ▼
App checks network (should be Sepolia)
         │
         ▼
If not Sepolia, app requests network switch
         │
         ▼
Wallet address displayed in UI
```

### 2. Donation Flow

```
User clicks "Donate Now" on campaign
         │
         ▼
DonationModal opens with campaign details
         │
         ▼
User enters amount and clicks "Confirm"
         │
         ▼
App calls sendDonation(contract, campaignId, amount)
         │
         ▼
ethers.js creates transaction
         │
         ▼
MetaMask shows transaction details
         │
         ▼
User confirms in MetaMask
         │
         ▼
Transaction sent to Ethereum network
         │
         ▼
Network confirms transaction (success/failure)
         │
         ▼
App records donation in Supabase
         │
         ▼
App updates campaign total
         │
         ▼
Success screen shows transaction hash
```

### 3. Data Sync Flow

```
Blockchain (Sepolia)
         │
         ├─► Transaction executed
         │   └─► Event emitted (DonationReceived)
         │
Supabase Database
         │
         ├─► App inserts donation record
         ├─► App updates campaign total
         ├─► App updates user profile
         │
         └─► Analytics calculated in real-time
```

## Database Schema

### campaigns table
```
- id (UUID) - Primary key
- title (text) - Campaign name
- description (text) - Campaign details
- goal_amount (text) - Goal in Wei
- current_amount (text) - Raised amount in Wei
- image_url (text) - Campaign image
- status (text) - active|inactive|completed
- created_at (timestamp)
- updated_at (timestamp)
- created_by (UUID) - Creator's user ID
- is_featured (boolean) - Featured flag
```

### donations table
```
- id (UUID) - Primary key
- campaign_id (UUID) - Foreign key to campaigns
- donor_wallet (text) - Ethereum address
- amount (text) - Amount in Wei
- transaction_hash (text) - Blockchain TX hash
- block_number (integer) - Block where TX confirmed
- timestamp_on_chain (integer) - Blockchain timestamp
- status (text) - pending|confirmed|failed
- created_at (timestamp)
```

### users table
```
- id (UUID) - Primary key
- wallet_address (text) - Unique Ethereum address
- display_name (text) - Optional name
- total_donated (text) - Total in Wei
- donation_count (integer) - Number of donations
- first_donation_at (timestamp)
- created_at (timestamp)
- updated_at (timestamp)
```

### analytics_cache table
```
- id (UUID) - Primary key
- period (text) - hourly|daily|weekly
- total_eth (text) - Total donations in Wei
- total_donations (integer) - Count
- unique_donors (integer) - Unique count
- top_campaign_id (UUID) - Top campaign
- timestamp_start (timestamp)
- timestamp_end (timestamp)
- created_at (timestamp)
- updated_at (timestamp)
```

## Technology Stack

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool & dev server
- **Tailwind CSS** - Utility-first styling
- **Lucide React** - Icon library

### Backend/Infrastructure
- **Supabase** - PostgreSQL database + API
- **ethers.js** - Ethereum blockchain interaction
- **MetaMask** - Wallet connection

### Blockchain
- **Solidity** - Smart contract language
- **Sepolia Testnet** - Development network
- **Ethereum Mainnet** - Production (future)

## API Interactions

### Supabase REST API
```
GET    /campaigns             - Fetch all campaigns
GET    /campaigns/:id         - Get single campaign
POST   /campaigns             - Create campaign (admin only)
GET    /donations             - Fetch donations
POST   /donations             - Record donation
GET    /users/:wallet         - Get user profile
POST   /users                 - Create user
PUT    /users/:wallet         - Update user
GET    /analytics_cache       - Get statistics
```

### Ethereum RPC Calls
```
eth_requestAccounts          - Request wallet
eth_accounts                 - Get connected accounts
eth_chainId                  - Get network chain ID
eth_sendTransaction          - Send transaction
eth_getBalance               - Get balance
wallet_switchEthereumChain   - Switch network
wallet_addEthereumChain      - Add network
```

## State Management

### Global State (React Context would be ideal)
Currently using React hooks:
- `walletAddress` - Connected wallet
- `currentPage` - Active page
- `selectedCampaign` - For donation modal
- `isCorrectNetwork` - Network verification

### Local Component State
- Form inputs
- Loading states
- Error messages
- Modal visibility

## Security Considerations

### 1. Authentication
- No backend auth (blockchain addresses as identity)
- MetaMask signature verification (optional)
- User identified by wallet address

### 2. Database Security
- Row Level Security (RLS) on all tables
- Public read for campaigns and donations
- Private write access for authenticated users
- No sensitive data stored

### 3. Smart Contract Security
- Owner-only campaign creation
- No user funds withdrawal (no rug pull)
- Transparent transaction logs
- Immutable donation records

### 4. Frontend Security
- No private keys stored
- All signing through MetaMask
- Environment variables for sensitive data
- CORS headers properly set

## Performance Optimizations

### 1. Data Caching
- Analytics cache table for aggregated stats
- Real-time dashboard updates
- Reduced database queries

### 2. Code Splitting
- Lazy loading of components
- Separate bundles per route
- Tree-shaking unused code

### 3. Image Optimization
- Responsive images with Tailwind
- Lazy loading for campaign images
- Placeholder gradients while loading

## Scalability

### Current Limits
- Supabase free tier: ~100K connections
- Sepolia testnet: suitable for development
- Contract gas limit: standard Ethereum

### Future Scaling
1. Move to Ethereum Mainnet (higher traffic)
2. Implement caching layer (Redis)
3. Pagination for large datasets
4. Off-chain data aggregation
5. GraphQL for flexible queries

## Error Handling

### User-Facing Errors
- MetaMask not installed
- Wrong network selected
- Insufficient funds
- Transaction failed
- Database errors

### Developer Errors
- Contract compilation failures
- Type mismatches
- Network configuration
- Deployment failures

## Deployment Pipeline

### Development
```
npm run dev
→ Local server on http://localhost:5173
→ Hot reload on changes
→ Console debugging available
```

### Build
```
npm run build
→ Vite compiles TypeScript
→ Tailwind processes CSS
→ Assets optimized
→ Output in dist/
```

### Production
```
Deploy dist/ to:
- Vercel (recommended)
- Netlify
- AWS S3 + CloudFront
- Any static host
```

## Monitoring & Analytics

### What We Track
- Total donations (blockchain)
- Donor count (blockchain)
- Campaign progress (database)
- User engagement (database)
- Transaction success rate

### How We Track
- Supabase built-in analytics
- Blockchain explorers (Etherscan)
- Browser console errors
- User session tracking

---

**Last Updated:** November 2024
**Architecture Version:** 1.0
**Status:** Production Ready
