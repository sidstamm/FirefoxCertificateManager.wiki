# Problem Statement
## Introduction

The goal of this project is to help Firefox users understand and have better control of who their browser trusts for security and secrecy. Mozilla maintains its own certificate authority root program and certificate manager. Right now, Firefox users have a limited set of things they can do with the built-in UI that governs this data. Some people want to remove the UI, others want to make it better. The purpose of this extension is to do both by providing a high-quality browser extension for Firefox to manage certificates and Certificate Authorities (CAs). This extension should provide complete control over CA roots and certificates that are trusted in Firefox.

## Overview

  Currently, users must navigate through a maze of tabs to view their trusted CAs and certificates. Once a user has finally reached the certificate manager window they see a lengthy list of CA names that they have probably never heard of with no graphics to indicate important information about what those names represent. With our project we will provide an extension that replaces this window with a new tab that displays the user’s CAs and certificates in a sensible and easily readable manner. They will also be able to see more advanced data than in the current window such as CA usage frequency and more info not available in the current window by accessing Mozilla’s SalesForce data on trusted CAs. The user will also be able to quickly edit settings about their CAs.

## Key Features

  For this project, a Firefox extension must be made that not only improves control over a user’s certificates and trusted CAs but also provides an intuitive UI that allows non-power users to easily see data about the CAs and certificates they trust and use. For this extension to be successful key features of the project must be:

* An intuitive and user friendly UI that allows users to quickly scan and understand what is known about their trusted CAs and certificates
* A UI in tab form following the style of newer Firefox settings views
* Provide advanced detail about root certificates such as frequency of use, etc.
* Allow users to manage root certificate settings and edit their trusted CAs
* Integrate with SalesForce to display extra data about the trusted CAs
* Categorize certificates to show anomalies such as self-signed certificates or untrusted CAs
* Have an audit action that provides statistics on how many of your roots are used, number of non-default roots, etc that can be used to grade the general health of the install
* Ability to export a machine-readable document that contains roots so that it can be shared

## Quality Attributes

The quality attributes that are key to this project's success are credibility, discoverability, and usability. This extension needs to be credible, it will be used to display all root certificates trusted by the user’s browser. The system should be usable by new users, allowing for more detailed information about the certificates to be accessed if they desire. The project must also be discoverable, additional information about the CAs and certificates can be found easily using the user interface with only the high level details for each certificate being displayed by default. Keeping these attributes in mind will allow the team to create a project that meets the specifications of the client.
