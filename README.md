# ArrayLength.sol
Contract deployed via Web3 ArrayLength.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract ArrayLength {
    uint[] public arr;

    function add(uint _num) public {
        arr.push(_num);
    }

    function getLength() public view returns (uint) {
        return arr.length;
    }
}
