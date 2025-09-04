### Product Requirements Document (PRD) V4.0: The Dumpster App

**Document Version:** 4.0
**Date:** September 4, 2025
**Project Name:** The Dumpster App
**Product Owner:** The Genesis User

***

#### 1.0 Executive Summary

This document outlines the requirements for "The Dumpster App," a self-deployable and "Bring Your Own Service" (BYOS) application. The name reflects its core purpose: to serve as a central, private ingestion point for any web content link. This initial version will focus on building a robust, universal link processor that automatically extracts content, uses AI for pre-processing, and organizes the output into the user's Google Drive. The app will be built on a "freemium" model, with the majority of its features available for free to the genesis user, allowing for a focused and practical development phase before any public release.

#### 2.0 Purpose and Goals

The primary goal is to create a functional, single-user prototype of "The Dumpster App" that automates the chaotic process of capturing and organizing web content. The system will be built to handle universal links and prioritize user autonomy, data privacy, and a low-resource footprint.

**Success Metrics:**
* **Functionality:** Successfully process and organize content from at least 90% of submitted links.
* **Reliability:** Run smoothly on a low-resource device (like a Raspberry Pi) without significant manual intervention for at least one month.
* **Flexibility:** Be easily configured and deployed by a single user.

***

#### 3.0 Target Users

This version is designed exclusively for the **genesis user**—a technically proficient individual who wants to create and test a personal knowledge management system that prioritizes data privacy and control.

***

#### 4.0 Core Features

**4.1 Universal Link Ingestion & Processing**
* **Any-Link Input:** The app will accept and process any given URL, regardless of the originating platform. It will not have hard-coded logic for specific sites in the initial version.
* **Core Functionality (Free - 90%):** For any link, the app will:
    * **Attempt Text Extraction:** Use general-purpose web scraping libraries to pull the main text from the page.
    * **AI-Powered Summarization:** Generate a concise summary of the extracted text using a self-hosted or user-provided AI model.
    * **Keyword/Topic Extraction:** Identify key themes and topics from the content.
    * **Original Reference:** Always include a link back to the original source.
    * **Output to Google Drive:** Save the processed content as a single, well-formatted document (e.g., Google Doc or PDF) in a user-configured Google Drive folder.

**4.2 Value-Added Premium Features (Future Scope - 10%)**
* **Advanced Extraction:** Specialized parsers to handle complex sites with anti-bot measures, paywalls, or heavy JavaScript. This would require the user to provide their own session cookies or authentication tokens.
* **Enhanced AI Models:** The ability to use more powerful or specialized AI models (e.g., for advanced Q&A generation or in-depth sentiment analysis) that may have higher processing costs.
* **Automated Categorization:** An AI that automatically categorizes content into an existing, dynamic folder structure based on user-defined rules. The free version will require the user to manually organize the output.

**4.3 System Architecture & Deployment**
* **Self-Contained:** The application will be provided as a **Docker container** or a similar package that can be easily deployed.
* **BYOS Model:** The user is responsible for providing their own API keys for Google Drive and a local or cloud-based AI service. The app will never have access to user credentials.
* **Low-Resource Footprint:** The application will be designed to be lightweight and run efficiently on a device with minimal resources, such as a used laptop or a Raspberry Pi.

***

#### 5.0 Technical Considerations & Risks

* **Universal Scraping:** The biggest technical risk is that a general-purpose scraper will fail on many sites. The initial version will not be able to handle these cases, but the design will allow for future integration of more robust, platform-specific parsers.
* **Authentication:** Handling content behind logins (like a Medium or LinkedIn post) will require a manual process initially, as the user will have to provide their own authentication tokens.
* **AI Processing Costs:** The user is responsible for the costs associated with the AI services they choose to use.