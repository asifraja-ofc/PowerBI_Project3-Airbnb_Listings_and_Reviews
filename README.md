# Airbnb Performance Dashboard

Project Overview

This is a 3-page interactive Power BI report that analyzes Airbnb listings and guest reviews across multiple global cities. It tells the story of how Airbnb grew over time, which cities and room types dominate the market, how guests rate their stays, how reviews vary through the year, and how host trust signals (identity verification and profile pictures) are distributed.


1. Business questions the dashboard answers

How did new listings grow, peak and decline over the years?
Which cities hold the largest market share of listings and reviews?
How do average prices differ across room types?
Which cities have the best overall and detailed ratings (accuracy, cleanliness, communication, location, value)?
How many listings are run by Superhosts compared with regular hosts?
How often do guests leave reviews, and how does review activity change by month and city?
What share of hosts are identity-verified and have a profile picture?


2. Key Performance Indicators (KPIs) & DAX Measures

Headline            KPI cards (Overview page)
KPI card	          Meaning
Listings          	Total number of listings
Hosts	              Number of hosts
Reviews	            Total number of reviews
City	              Top city in the data
Property type      	Main property type


4. DAX measures created

Total listings  :	Count of listings
Entire place, Private room, Hotel room, Shared room  :	Listing count by room type
Superhost Listings, No Superhost Listings  :	Listings run by Superhosts vs regular hosts
Avg price  :	Average nightly price
Average rating  :	Average overall review score
City rank  :	Ranks cities by number of listings (RANKX)
Cumulative listings / Cumulative %  :	Running share of listings by city rank, used for a Pareto-style analysis
Total reviews, Reviewers, Total Reviewers (All)	Review and reviewer counts (DISTINCTCOUNT)
% of monthly reviews  :	Each city's share of reviews in a month
Cumulative Reviewers, Cumulative Reviewers by Review Count, Cumulative % of Reviewers  : 	Pareto of reviewers by how many reviews they write
Verified_profile%, Verified_noprofile%, Notverified_profile%, Notverified_noprofile%	:  Share of hosts by identity verification and profile picture status


5. Key Insights & Findings

5.1 Growth story of Airbnb (Overview page)
New listings reached their highest point in 2015.
In 2016 and 2017, growth slowed because of tightening local regulations, yet Airbnb turned profitable in the second half of 2016, and 2017 was its first full year of generating income.
A second big slowdown followed due to the COVID-19 pandemic, which cut new listings sharply.
The timeline was summarized into five phases: Introduction, Growth, Maturity, Decline and Reinvention.

5.2 City market share (Ratings page)
Paris has the highest number of listings among all cities.
New York City (NYC) and Sydney hold second and third place.
The top 3 cities together account for 48.4% of the total, which shows a strong concentration of the market in a few cities (the Pareto pattern in the cumulative % line).

5.3 Pricing and room types
Room types are split into Entire place, Private room, Hotel room and Shared room; the average price chart shows which room type earns the most per night. Hotel Rooms has the highest average price at $800 and Private Room has the lowest at $462.

5.4 Quality and ratings
Ratings are tracked on 6 dimensions: accuracy, cleanliness, communication, location, value and overall rating. → Add: "Mexico City has the highest average rating of 94.84 and Hong Kong has the lowest at 89.71.

6. Business Recommendations
Focus on top markets: Since a few cities (Paris, NYC, Sydney) make up nearly half of the total, concentrate marketing and host-acquisition efforts there, while testing growth in smaller cities.
Plan around seasonality: Use review and booking peaks to set dynamic pricing and run promotions in low months.
Grow the Superhost program: Encourage more hosts to reach Superhost status to raise guest trust and ratings.
Improve weak rating areas: Work with hosts on the lowest-scoring dimension (for example accuracy of listing descriptions or cleanliness).
Boost trust signals: Push hosts to verify their identity and add profile pictures to increase guest confidence.
Encourage repeat reviewers: Reward guests who review often to improve review volume and quality.
Use history to plan ahead: Learn from the growth, decline and reinvention phases to build strategies that are resilient to regulation and market shocks.

Acknowledgement
Dataset from Maven Analytics : https://mavenanalytics.io/data-playground/airbnb-listings-reviews

