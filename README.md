# Vesting-Contract
Vesting Contract
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Vesting {
    address public beneficiary;
    uint256 public releaseTime;

    constructor(address _beneficiary, uint256 _releaseTime) payable {
        beneficiary = _beneficiary;
        releaseTime = _releaseTime;
    }

    function release() public {
        require(block.timestamp >= releaseTime, "Not yet");
        payable(beneficiary).transfer(address(this).balance);
    }
}
