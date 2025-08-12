## Mentora — Minimal Use Cases

Mentora is a decentralized marketplace for group mentoring sessions. Users coordinate live video sessions (via LiveKit) and lock payments on-chain. Below are the minimal, end-to-end use cases for each actor.

### Actors

- **Visitor**: Anyone browsing the app without connecting a wallet.
- **Participant (Mentee)**: Joins sessions and pays an on-chain fee to attend.
- **Mentor**: Expert providing the session; can register, accept, cancel, and complete sessions.
- **Session Organizer**: Any wallet that creates a session (may be the mentor or a third party).
- **Owner/Admin**: Contract owner; manages platform-level settings and fees.
- **System (Backend)**: Issues LiveKit tokens and manages rooms; frontend consumes these APIs.

### Prerequisites

- Wallet connected to Arbitrum Sepolia.
- ERC20 balance and allowance when required.

## Visitor

- **Browse sessions**: Open Sessions page to view recently created sessions and details (mentor, start time, price, capacity, state).
- **View mentors**: Open Mentors page to preview mentor-related info (limited until wallet connect).
- **Connect wallet**: Prompted when taking any on-chain action.

## Participant (Mentee)

- **Join public session**
  - Connect wallet.
  - Approve token spend for Sessions contract for at least the min amount per participant.
  - Call `joinSession(sessionId, amount)` from the UI.
  - Result: deposit is locked in the Sessions contract; you appear as a participant.
- **Abandon before mentor accepts**
  - If session state is Created, call `abandonSession(sessionId)` to get a refund and leave the participant list.
- **Attend live video**
  - Frontend requests a LiveKit token and joins the room named by `sessionId`.
- **If mentor cancels**
  - All participants are refunded automatically.

## Mentor

- **Register as mentor**
  - Connect wallet; call `createMentor()` on Mentors contract via Mentors page.
  - Toggle availability with `MentorSetActive(flag)` when needed.
- **Accept session**
  - From Mentors page, call `acceptSession(sessionId)` once minimum conditions are met.
  - Result: session funds become locked (state: Accepted).
- **Run the session**
  - Join the LiveKit room for `sessionId` and conduct the session.
- **Complete session**
  - After the session, call `completeSession(sessionId)` to receive funds minus platform fee.
- **Cancel session**
  - If necessary (state Created or Accepted), call `cancelSession(sessionId)`; all participants are refunded and session moves to Cancelled.

## Session Organizer

- **Create public session**
  - Provide: mentor address, max participants, start time, min amount per participant, and an upfront deposit amount.
  - Call `createSession(mentor, maxParticipants, participants[], startTime, minAmount, amount, isPrivate=false, marketplace=<your choice>)`.
  - Notes: The creator’s `amount` is deposited into the contract; participants then join individually with their deposits.
- **Create private session**
  - Provide a fixed `participants[]` list whose length equals `maxParticipants`.
  - Set `isPrivate=true` and deposit `amount >= minAmount * participants.length`.
  - Result: full session is prepaid by the creator; participants need not call `joinSession`.

## Owner/Admin

- **Pause mentors registry**
  - Toggle `pause()`/`unpause()` on Mentors contract to stop/start mentor registrations and status changes.
- **Blacklist mentor**
  - Call `setBlacklist(address, flag)` to mark a mentor as invalid.
- **Withdraw platform fees**
  - From Sessions contract, call `withdraw(token, recipient, amount)`; amount must be ≤ accumulated fees (`getContractBalance(token) - totalDeposited`).
- **Mint test tokens (dev only)**
  - Use MockERC20 `mint(address, amount)` from Owner page for local testing.

## System (Backend)

- **Issue LiveKit token**
  - API creates a short-lived token bound to `sessionId` and participant identity.
  - Frontend retrieves token via `app/api/connection-details` or backend `livekit/tokens` endpoint.
- **Rooms lifecycle**
  - Rooms are created on-demand (first join) and can be listed/deleted via backend endpoints.

## States and Payments (at a glance)

- **Session states**: Created → Accepted → (Completed | Cancelled).
- **Participant refund paths**:
  - Abandon while Created: immediate refund to participant.
  - Mentor cancels (Created or Accepted): refunds all participants.
- **Mentor payout**: On `completeSession`, mentor receives `sessionDeposited - fee`.

## Open Questions (to refine next)

1. Tokens: Which ERC20 is intended on mainnet (USDC?) vs allowing native gas token? Any multi-token support desired?
2. Organizer deposits: For public sessions, should the creator be required to pre-deposit at creation, or only participants fund the session?
3. Access control: Should only mentors be allowed to create sessions where they are the mentor, or do we keep third-party organizers?
4. LiveKit mapping: Do we want strict 1:1 `sessionId` ↔ `roomName`, and should rooms auto-expire post-completion?
5. Recording/tokenization: Are recordings and on-chain tokenization part of the MVP, or a later phase?

If you confirm these, I’ll expand flows (edge cases, disputes, no-shows, scheduling, ratings, royalties) and add UI/contract checklist steps per use case.
