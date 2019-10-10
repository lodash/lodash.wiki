# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## <sub>v1.1.2</sub>
#### _October 9, 2019_ — [Diff](https://source.vertace.com/Vertace/MemberDetails-API/compare/v1.1.1...v1.1.2)
##### Removed
- Booth agent create endpoint

## <sub>v1.1.1</sub>
#### _October 4, 2019_ — [Diff](https://source.vertace.com/Vertace/MemberDetails-API/compare/v1.1.0...v1.1.1)
##### Added
-   Find member by Voter ID
-   Missing boothagent routes
##### Changed
-   Find by Voter ID function will find by both raw voter id and formatted id
##### Fixed
-   Memory leak in tamil suggestion api

## <sub>v1.1.0</sub>
#### _October 4, 2019_ — [Diff](https://source.vertace.com/Vertace/MemberDetails-API/compare/v1.0.22...v1.1.0)
#### Added
-   Booth agent features

## <sub>v1.0.22</sub>
#### September 25, 2019_ — [Diff](https://source.vertace.com/Vertace/MemberDetails-API/compare/v1.0.21...v1.0.22)
##### Added
-   CHANGELOG.md
-   Script to delete all branches not on remote
##### Changed
-   Use ShowSubAreas to toggle between including/not including children areas in postings filter API
-   District Report count also include counts of children areas individually
