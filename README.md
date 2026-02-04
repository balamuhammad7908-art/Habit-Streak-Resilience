# Habit Streak Resilience

## Overview

Habit Streak Resilience is a smart contract system built on the Stacks blockchain using Clarity. This project addresses the psychological challenge of "all-or-nothing thinking" that often derails habit formation when streaks break. By providing grace periods and momentum-based tracking, it helps users maintain motivation and resilience in their habit-building journey.

## Problem Statement

Traditional habit tracking apps use binary streak counters that reset to zero after a single missed day. This all-or-nothing approach can be demotivating and doesn't reflect the reality of habit formation, where occasional lapses are normal and shouldn't negate weeks or months of consistent effort.

## Solution

The Habit Streak Resilience system implements two core mechanisms:

### 1. Grace Period Manager
- Provides a 1-day buffer before streak resets
- Allows users to maintain their streak momentum despite occasional lapses
- Prevents psychological discouragement from single missed days

### 2. Momentum Preservation
- Tracks 7-day rolling averages instead of binary streaks
- Provides a more nuanced view of habit consistency
- Shows trend-based progress rather than absolute perfection

## Architecture

The system consists of two independent smart contracts:

- **grace-period-manager.clar** - Manages grace periods and streak protection
- **momentum-preservation.clar** - Calculates and tracks rolling averages and momentum scores

## Key Features

- **Decentralized Habit Tracking**: All data stored on-chain for transparency and persistence
- **User-Owned Data**: Each user controls their own habit records
- **Flexible Grace Periods**: Configurable buffer system for missed days
- **Momentum Metrics**: Rolling average calculations for realistic progress tracking
- **No Cross-Contract Dependencies**: Each contract operates independently

## Technical Stack

- **Blockchain**: Stacks
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet
- **Testing**: Clarinet testing suite

## Smart Contracts

### Grace Period Manager
Handles streak protection logic by:
- Recording check-ins for each user's habits
- Tracking grace period usage
- Managing streak counts with buffer protection
- Preventing streak resets for 1-day lapses

### Momentum Preservation
Calculates habit momentum by:
- Maintaining 7-day activity windows
- Computing rolling completion rates
- Providing momentum scores (0-100%)
- Tracking consistency trends over time

## Use Cases

1. **Fitness Enthusiasts**: Track workout habits without fear of losing progress from rest days
2. **Learning Goals**: Maintain study streaks while allowing for sick days or emergencies
3. **Wellness Tracking**: Monitor meditation, sleep, or nutrition habits with realistic flexibility
4. **Productivity**: Track work habits while accounting for weekends or planned breaks

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for deployment
- Basic understanding of Clarity smart contracts

### Installation

```bash
# Clone the repository
git clone https://github.com/balamuhammad7908-art/Habit-Streak-Resilience.git

# Navigate to project directory
cd Habit-Streak-Resilience

# Check contracts
clarinet check

# Run tests
clarinet test
```

### Deployment

```bash
# Deploy to testnet
clarinet deployment generate --testnet

# Apply deployment
clarinet deployment apply --testnet
```

## Contract Interaction

### Recording a Check-in (Grace Period Manager)
```clarity
(contract-call? .grace-period-manager check-in u1)
```

### Checking Grace Status
```clarity
(contract-call? .grace-period-manager get-grace-status u1)
```

### Recording Activity (Momentum Preservation)
```clarity
(contract-call? .momentum-preservation record-activity u1 true)
```

### Getting Momentum Score
```clarity
(contract-call? .momentum-preservation get-momentum-score u1)
```

## Data Privacy

All habit data is associated with the user's Stacks address (tx-sender). The contracts do not store personally identifiable information, only:
- Habit IDs (user-defined integers)
- Timestamp data (block heights)
- Activity booleans
- Calculated metrics

## Development Roadmap

- [x] Core contract implementation
- [x] Grace period logic
- [x] Rolling average calculations
- [ ] Enhanced testing coverage
- [ ] Frontend integration
- [ ] Mobile app support
- [ ] Social features (optional sharing)
- [ ] Multi-chain deployment

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass with `clarinet test`
5. Submit a pull request with clear description

## Security Considerations

- All contract functions validate user permissions
- Arithmetic operations include overflow protection
- No external dependencies or cross-contract calls
- Immutable contract deployment (cannot be upgraded)

## License

MIT License - See LICENSE file for details

## Authors

- **Warp Agent** - Initial implementation
- Co-Authored-By: Warp <agent@warp.dev>

## Acknowledgments

- Built with Clarinet by Hiro Systems
- Inspired by behavioral psychology research on habit formation
- Community feedback from Stacks ecosystem

## Support

For questions, issues, or feature requests:
- Open an issue on GitHub
- Join the Stacks Discord community
- Review the Clarity documentation

## Links

- [Stacks Blockchain](https://www.stacks.co/)
- [Clarity Language](https://docs.stacks.co/clarity/)
- [Clarinet Documentation](https://docs.hiro.so/clarinet/)
- [Hiro Developer Tools](https://www.hiro.so/)

---

**Remember**: Progress over perfection. Every day is a new opportunity to build resilient habits.
