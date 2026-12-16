---
title: Pretty Penny Finance Website
description: An interactive loan repayment calculator with financial data sourced from Google Sheets and cached within an existing WordPress website.
client: Pretty Penny Finance
studio_agency: Simtail Solutions
url: https://prettypennyfinance.com.au/
year: 2023
role:
  - Developer
images:
  preview:
    src: ./images/pretty-penny-finance/pretty-penny-finance-preview.webp
    alt: Pretty Penny Finance homepage
---
Pretty Penny Finance is a finance brokerage specialising in loans for cosmetic surgery, general and cosmetic dentistry, and fertility treatments. Their website was designed to help prospective borrowers explore their financing options, estimate loan repayments, and begin the application process online.

I joined the project after much of the original development had already taken place. Parts of the website were already live, while others still required development. With no technical documentation available, much of my early involvement was spent getting familiar with the existing implementation.

My work included resolving issues with the existing website, integrating the frontend of a custom loan application system, and developing an interactive loan repayment calculator. Interestingly, one of the more important technical decisions I made during this project came down to the client's preference for working with spreadsheets.
## The Brief
The main feature I was tasked with developing was an interactive loan repayment calculator. Visitors needed to be able to adjust values using sliders and see their estimated repayments change as they interacted with the calculator.

The client also needed the ability to update the financial values used in the calculations from time to time without requiring changes to the website itself.

Alongside this, there were several outstanding issues with the existing WordPress website, and a separately developed loan application system needed to be brought into line with the visual design of the main site.
## The Challenge
Taking over an existing website is often a fairly straightforward process. That was not the case with this project.

Several developers had contributed to the project before I became involved, and there was no documentation to work from. I had to do a fair bit of investigative work to understand how the different parts of the website fitted together and what remained to be completed.

Some of the existing page builder functionality was no longer working as intended, leaving parts of the website in need of rebuilding. I also had to familiarise myself with how the WordPress website interacted with a separate application built using Laravel.

With limited technical information available and communication with the client being somewhat indirect and infrequent, much of my time during the early stages of the project was spent investigating the existing implementation and determining what needed to be done next.
## My Approach
My initial approach to the calculator was fairly conventional. I envisaged building an administrative interface within WordPress, with a form allowing the client to manage the financial values and store them in the website's database.

It was early on in development that I became aware of the client's apprehension towards unfamiliar technology and their strong preference for working with spreadsheets. I briefly puzzled over how I was going to factor that detail into the development of the project, when it hit me:

Why not use the spreadsheet itself?

I decided to use Google Sheets as the source of the financial data. Using one of Google's APIs, I was able to retrieve the values directly from a spreadsheet maintained by the client and make them available within WordPress.

There was little reason to retrieve that data from Google every time someone visited the website. The financial values were not expected to change particularly frequently, so I implemented a mechanism to retrieve and cache the data within WordPress, avoiding unnecessary API requests.

Rather than asking the client to adapt to the way I had designed the system, I adapted the system to the way the client already worked. The client could continue using a familiar tool without needing to concern themselves with how that data was being used by the website.
## The Build
The loan repayment calculator was designed around a series of interactive slider controls, allowing prospective borrowers to explore different loan scenarios and see their estimated repayments change in real time.

By caching the financial data within WordPress, the calculator could operate without relying on a live connection to Google Sheets, while still accommodating updates made by the client.

The calculator was only one part of the development work, however.

The existing WordPress website had been built using a page builder, but some of its shortcodes were no longer functioning correctly. Rather than continuing to work around these issues, I moved the affected parts of the website over to Elementor, rebuilding sections while retaining the existing visual direction.

Another interesting aspect of the website was its loan application system. Having already been developed as a separate Laravel application, it was essentially a traditional paper-based loan application translated into a multi-step online form.

Although the underlying application had been completed, its frontend lacked the visual treatment of the main website. My work involved implementing and styling the frontend form, bringing the two parts of the website into line with one another without needing to modify the underlying Laravel application.

Between the calculator, the page builder migration, and the loan application interface, much of the development work involved bringing together several independently developed parts of the website and making them work as a cohesive whole.
## The Outcome
The finished calculator gave prospective borrowers an interactive way to explore estimated loan repayments, while allowing the client to maintain the underlying financial values through a spreadsheet.

The project brought together several different technologies, including WordPress, Laravel, and Google Sheets. Much of the work involved understanding how those different parts fitted together and making improvements without disrupting functionality that was already in place.

For me, the more interesting aspect of this project was how the client's own working habits influenced the technical implementation of the calculator. I could have built another administrative interface, but doing so would have introduced an unnecessary barrier for the person responsible for maintaining the data.

Sometimes the better solution is not to introduce a new tool, but to make better use of one that is already there.
## Key Contributions
- Designed and developed an interactive loan repayment calculator.
- Integrated Google Sheets as an external source of financial data.
- Implemented data caching within WordPress to minimise unnecessary API requests.
- Enabled the client to maintain financial values through a familiar spreadsheet interface.
- Investigated and resolved issues within an inherited WordPress implementation with no technical documentation.
- Rebuilt affected sections of the website using Elementor.
- Implemented and styled the frontend of an existing Laravel-based loan application system to align with the visual design of the main website.