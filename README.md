# Advanced-NFT-Staking-with-Reward-Per-Second
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/IERC721.sol";
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract AdvancedNFTStaking is Ownable, ReentrancyGuard {
    IERC721 public nft;
    IERC20 public rewardToken;
    uint256 public rewardPerSecond = 1e18 / 86400; // ~1 token per day

    struct Stake {
        address owner;
        uint256 stakedAt;
    }

    mapping(uint256 => Stake) public stakes;

    event Staked(uint256 tokenId, address owner);
    event Unstaked(uint256 tokenId, uint256 reward);

    constructor(address _nft, address _rewardToken, address initialOwner) Ownable(initialOwner) {
        nft = IERC721(_nft);
        rewardToken = IERC20(_rewardToken);
    }

    function stake(uint256 tokenId) external nonReentrant {
        require(nft.ownerOf(tokenId) == msg.sender, "Not owner");
        nft.transferFrom(msg.sender, address(this), tokenId);
        stakes[tokenId] = Stake(msg.sender, block.timestamp);
        emit Staked(tokenId, msg.sender);
    }

    function unstake(uint256 tokenId) external nonReentrant {
        Stake memory s = stakes[tokenId];
        require(s.owner == msg.sender, "Not staker");
        delete stakes[tokenId];

        uint256 reward = (block.timestamp - s.stakedAt) * rewardPerSecond;
        nft.transferFrom(address(this), msg.sender, tokenId);
        if (reward > 0) rewardToken.transfer(msg.sender, reward);

        emit Unstaked(tokenId, reward);
    }
}
