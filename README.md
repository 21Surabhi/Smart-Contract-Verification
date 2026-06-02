Automated Formal Verification and Fuzzing for Web3 Smart Contracts
Objective

Build a system that analyzes Web3 smart contracts using symbolic execution, SMT solving (Z3), and fuzzing to detect vulnerabilities and verify security invariants.

Problem Overview

Smart contracts often manage valuable digital assets and are difficult to modify after deployment. Traditional testing cannot explore all possible execution paths.

This project aims to combine formal verification and fuzzing techniques to identify vulnerabilities and verify critical security properties in smart contracts.

Proposed Architecture
Main Verification Pipeline
Solidity Contract
        |
        v
Compile
        |
        v
Bytecode
        |
        v
Parser
        |
        v
Symbolic Execution
        |
        v
Path Constraints
        |
        v
Z3 SMT Solver
        |
        v
Invariant Verification
        |
        v
Security Report
Parallel Track
Fuzzing Engine
        |
        v
Vulnerability Discovery
