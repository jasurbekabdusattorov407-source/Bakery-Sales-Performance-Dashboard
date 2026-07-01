Bakery Sales Performance Dashboard

I built this dashboard to understand how sales, profit, and product mix perform across regions and months for a bakery business - and to see which categories and regions drive the most revenue.

Tool: Apache Superset (self-hosted via Docker)


What's inside

This wasn't just a dashboard-building exercise - I set up the entire analytics stack myself. I deployed Apache Superset from scratch using Docker, configured the environment, connected it to the database, built the dataset, and then designed the dashboard on top of it. So this project covers both the engineering side (infrastructure, deployment, configuration) and the analytics side (KPIs, charts, insights).

Main dashboard covers 42 records across 4 regions (Andijon, Namangan, Samarqand, Toshkent) and 3 categories (Pastries, Confections, Desserts), tracked monthly from February to May 2026.

Key metrics

Total Sales: $178,200
Total Profit: $53,460
Units Sold: 6,570
Profit Margin: 30.0%

Line of Sales

Monthly sales trend broken down by category. Pastries lead consistently and trend upward month over month, ending near $17K by May. Confections and Desserts stay flatter, in the $6K-8K range.

Sales Percentage

Pastries make up 46.97% of total sales, Confections 28.11%, and Desserts 24.92%. Pastries are the clear leader.

Region Bar

Toshkent and Samarqand post the strongest numbers for Pastries (21.3k and 24.5k). Namangan leads in Confections (20.1k). Andijon is the weakest region overall.

If you're planning a regional push, prioritize Toshkent and Samarqand for pastry-focused campaigns.

Quantity & Profit

Chocolates and Cakes generate the most profit despite moderate unit volume (513 and 422 units), while Ice Cream sells the most units (1.35k) but converts to lower profit relative to volume. Puddings and Muffins are the weakest performers on both counts.

Sales Treemap

Confections is the largest single category at 50.1k, followed by Pastries at 44.4k and Desserts at 39.3k. Within Confections, Milk and Dark Chocolate are the top individual products. Within Pastries, Cheesecake and Red Velvet Cake stand out.

Drill through (filters: date, region, category)

Taking Toshkent + Namangan, Confections + Desserts as an example:
- Total Sales drops to $47,800, Total Profit to $14,340
- Units Sold falls to 2,193, but Profit Margin holds steady at 30.0%
- Desserts and Confections split almost evenly (46.86% / 53.14%) within this filtered view
- Namangan and Toshkent perform comparably once Pastries are excluded

Where sales come from

Toshkent > Samarqand > Namangan > Andijon

Top category overall

Pastries, driven mainly by Toshkent and Samarqand.

Quick takeaways

- Leading category: Pastries (46.97% of total sales)
- Strongest region: Toshkent
- Profit margin holds steady at 30% across regions and filters
- Chocolates and Cakes are the most profitable individual products
- Puddings and Muffins underperform on both units and profit

What I learned

Profit margin staying flat at 30% even when filtering down to specific regions and categories was interesting - it suggests pricing and cost structure are consistent across the business rather than varying by region.

Pastries dominating sales makes sense given they lead in both units and revenue, but the treemap showed that Confections is actually the largest category by product breadth once you look past the top-line pie chart - it just doesn't concentrate as heavily in one or two hero products the way Pastries does with Cheesecake and Red Velvet Cake.

Building this end-to-end also reinforced that a good dashboard is only half the work - getting Superset deployed, connected, and stable in Docker took as much effort as designing the charts themselves.

Connect with me

LinkedIn: https://www.linkedin.com/in/jasurbek-abdusattorov-46a39439b
GitHub: https://github.com/jasurbekabdusattorov407-source
