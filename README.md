# proyecto_rappiplus_experimento_y_estadisticas_semestrales
RappiPlus Proyect: Semiannual experiment and statistics

RappiPlus-From-Data-to-Business-Decisions

Analysis of the performance of RappiPlus, a subscription service within the Rappi ecosystem, to determine whether the business is profitable, at which stage of the purchase process users are lost, whether users come back, and whether product changes have an impact.

The tools used are Python (pandas, numpy, seaborn, matplotlib and scipy), SQL (queries with CTEs on PostgreSQL) and Power BI for the dashboard.

Executive summary

Context & objective:

Central question of the analysis: is RappiPlus meeting its goal of increasing purchase frequency and the value generated per user?

The analysis shows that the business is profitable, but with a small margin once product costs and marketing investment are deducted. The largest loss of users occurs in the payment process, retention is high during the first weeks but drops significantly by the third, and the tested change to the checkout interface showed no significant impact on conversion.

Data coverage:

The analysis covers 2025 activity in 3 countries: Argentina, Colombia and Mexico. Three datasets were used in Python (rappiplus_orders_raw.csv with 25,100 orders, rappiplus_catalog.csv with 7 products and rappiplus_marketing_spend.csv with 1,620 spend records), the events, users and user_activity tables in SQL, and an A/B experiment on the checkout with 10,000 users (experiment_checkout_ui.csv).

Data coverage:

The analysis covers 2025 activity in 3 countries: Argentina, Colombia and Mexico. Three datasets were used in Python (rappiplus_orders_raw.csv with 25,100 orders, rappiplus_catalog.csv with 7 products and rappiplus_marketing_spend.csv with 1,620 spend records), the events, users and user_activity tables in SQL, and an A/B experiment on the checkout with 10,000 users (experiment_checkout_ui.csv).

Methodology:

The cleaning processes applied consisted of standardizing the pais (country) column (for example, "mexico" and "Mexico"), converting the fecha_hora_pedido and fecha columns to date format, removing 100 duplicates and 4 rows with negative quantities or amounts, and filling null values with the median (numerical variables) or the mode (categorical variables).

To calculate profitability, orders were joined with the catalog using nombre_producto (product name), and revenue, costs and marketing investment were obtained. The conversion funnel and cohort retention were calculated with SQL queries, and the experiment's impact was evaluated with a chi-square test on a contingency table (α = 0.05). The results are presented in a Power BI dashboard with two pages: Overview_Ejecutivo (KPIs, time trend and charts by category) and Análisis_Detallado (product detail with filters).

Initial findings:

Question	                             Result
Total revenue	                         $ 51,966,981.56
Total product costs	                   $ 43,124,816.01
Marketing investment                   $ 2,871,843.53
Profit (revenue − costs − marketing)	 $ 5,970,322.02 (≈ 11.5% of revenue)

- Best-selling product:                  Vacuum-Pro-Black (4,200 orders)
- Cumulative funnel conversion:	         77.8% (7,796 users with a first visit → 6,068 purchases)
  
- Largest funnel leak:	begin_checkout → add_payment_info (86.6% continue, 13.4% are lost)
- Retention by cohort:	Week 1 ≈ 84–89%, week 3 ≈ 59–69%
- A/B experiment (checkout):	Control 15.7% vs. treatment 16.3% (p = 0.43), no significant difference

The most important patterns are: 
(1) the step with the most loss is the one from starting checkout to registering the payment method, while almost all users in payment method status end up buying (99.7%); 
(2) retention drops by about 20 points between week 1 and week 3; and 
(3) marketing spend is distributed similarly across channels, with somewhat higher investment in paid search ($ 1.04M).

Important: marketing investment in the profit calculation. In the notebook, the variable Inversion_en_marketing ($ 2,871,843.53) was calculated but was not considered as part of the total cost when obtaining the profit (Profit = Ingreso_total − Costo_total, which gives $ 8,842,165.55). Including it, the real profit is $ 5,970,322.02, which is the figure used in this README.

The Profit total measure in the Power BI dashboard repeats the same omission and should be corrected as well.

Note: revenue, the average ticket ($ 2,083) and the average quantity per order (7.1) are inflated by an outlier order (20,000 units and $ 8.84M), which has not yet been treated. For this reason, the average ticket is much higher than the median (≈ $ 342).

Recommendations

- It is recommended to prioritize optimizing the payment step, since it is where the largest loss of users is concentrated (for example, simplifying the registration of the payment method and expanding the available options). Since the checkout interface change that was tested had no significant impact, it is advisable to design new experiments focused on that stage rather than expecting improvements from visual adjustments alone.

- For retention, it is suggested to implement reactivation actions (for example, notifications or benefits) between week 2 and week 3, when the largest drop is observed.

- Finally, before making budget decisions, outliers should be treated and profit should always be reported net of marketing spend.











