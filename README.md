
# Exploratory Data Analysis of Brazilian E-Commerce (Olist)
## Project Overview

This project performs an end-to-end exploratory data analysis (EDA) on the Brazilian E-Commerce Public Dataset by Olist.
The objective is to analyze order behavior, delivery performance, customer satisfaction, payment methods, cancellations, and discount patterns to derive actionable business insights.

The analysis focuses on understanding how operational factors such as delivery delays, payment types, and discounts influence customer experience and order outcomes.

## Dataset

- Source: Kaggle – Brazilian E-Commerce Public Dataset by Olist

- Description: Multiple relational tables containing order, customer, product, payment, review, and delivery information

- Note: Raw dataset files are not included in this repository due to size constraints

## Key Analysis Areas

- Order value distribution and revenue patterns

- Delivery performance and delay analysis

- Customer review score distribution

- Impact of delivery delays on customer satisfaction

- Product category sensitivity to delivery delays

- Payment method vs order cancellation risk

- Relationship between discounts, order value, and cancellations

  ## Key Insights

- Most orders are delivered on or before the estimated delivery date, indicating strong overall logistics performance

- Delivery delays have a clear negative impact on customer review scores

- Certain product categories are highly sensitive to delivery delays, showing sharper drops in customer satisfaction

- Cancellation rates vary by payment method, with voucher-based payments showing relatively higher risk

- High-value orders are rarely canceled and typically receive minimal discounts

- No strong evidence suggests that heavily discounted high-value orders are more prone to cancellation

## Tools & Technologies Used

- Python

- Pandas, NumPy

- Matplotlib, Seaborn

- Jupyter Notebook

## Project Structure
EDA-Olist-Ecommerce/

│

├── EDA_olist.ipynb        # Final analysis notebook

├── EDA_olist.pdf         # PDF version of the notebook (optional)

├── README.md             # Project documentation

└── requirements.txt      # Python dependencies

## Conclusion

This project demonstrates a structured, business-focused exploratory data analysis approach, highlighting how delivery performance, payment behavior, and product characteristics influence customer satisfaction and order outcomes.
The insights derived can support data-driven decisions in logistics optimization, payment strategy, and customer experience management.
