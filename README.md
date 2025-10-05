# sql-project
Project Title:

User Interaction Analysis Using SQL

Project Description:

This project focuses on analyzing user behavior on a website by studying their interactions such as page views, ad clicks, and impressions across different pages. The dataset contains columns like user_id, page_id, and interaction_type. The goal was to understand how frequently each user interacts with different types of activities and to identify the most active users on the platform.

Using SQL, I performed data aggregation and grouping to calculate the number of interactions per user and per page. The analysis helped in identifying engagement trends and user activity patterns which can be used to improve website performance and marketing strategies.

Key SQL Query Used:
SELECT 
    user_id,
    page_id,
    interaction_type,
    COUNT(*) AS total_interactions
FROM 
    user_interactions
GROUP BY 
    user_id,
    page_id,
    interaction_type
ORDER BY 
    user_id,
    total_interactions DESC;
