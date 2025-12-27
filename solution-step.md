## Supply Chain Data Analysis - Solution Steps

### Overview
This document outlines the step-by-step approach to perform Exploratory Data Analysis (EDA) on the supply chain dataset to optimize operations and derive actionable insights.

### Dataset Information
- **Dataset**: `supply_chain_data.csv`
- **Total Records**: 100 entries
- **Total Columns**: 24 columns
- **Key Columns**: Product type, Supplier name, Order quantities, Lead time, Revenue generated, Costs, Stock levels, etc.

---

### Step 1: Data Loading and Initial Exploration

#### 1.1 Import Required Libraries
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computations
- **matplotlib**: Basic plotting
- **seaborn**: Statistical visualizations
- **scipy**: Statistical functions (for Q-Q plots)

#### 1.2 Load Dataset
- Load the CSV file using `pd.read_csv()`
- Store in DataFrame `df`

#### 1.3 Initial Data Inspection
- **df.head()**: Examine first 5 rows to understand data structure
- **df.info()**: Check data types, non-null counts, and memory usage
- **df.describe()**: Generate summary statistics for numerical columns

#### 1.4 Setup Plotting Configuration
- Configure consistent plotting style (seaborn-darkgrid/ggplot fallback)
- Set figure size, DPI (300 for high quality), font sizes
- Create `plots/` directory for saving visualizations

---

### Step 2: Task 1 - Analyze Distribution of Order Quantities

#### 2.1 Objective
Understand the distribution pattern of order quantities to identify trends, outliers, and central tendencies.

#### 2.2 Methodology
Created a comprehensive 2x2 subplot visualization:
- **Histogram**: Frequency distribution with mean and median lines
- **Box Plot**: Identify outliers and quartiles
- **KDE Plot**: Smooth density estimation
- **Q-Q Plot**: Normality assessment using scipy.stats

#### 2.3 Key Metrics Calculated
- Mean, median, standard deviation
- Skewness and kurtosis
- Min, max, quartiles

#### 2.4 Output
- Visualization saved to: `plots/01_order_quantities_distribution.png`
- Summary statistics printed to console

---

### Step 3: Task 2 - Identify Top Suppliers Based on Number of Orders

#### 3.1 Objective
Determine which suppliers have the highest order volume to prioritize supplier relationships.

#### 3.2 Methodology
- Count orders per supplier using `value_counts()`
- Select top 10 suppliers
- Create dual visualization:
  - **Horizontal Bar Chart**: Easy comparison with value labels
  - **Pie Chart**: Proportional distribution view

#### 3.3 Analysis
- Identifies suppliers with highest order frequency
- Shows distribution percentage among top suppliers

#### 3.4 Output
- Visualization saved to: `plots/02_top_suppliers.png`
- Top 10 suppliers list printed

---

### Step 4: Task 3 - Explore Relationship Between Delivery Delays and Order Quantities

#### 4.1 Objective
Investigate if delivery delays correlate with order quantities to identify potential bottlenecks.

#### 4.2 Methodology
**Delay Calculation**:
- `Delivery delay = Lead time - Shipping times`
- `Manufacturing delay = Lead time - Manufacturing lead time`

**Visualizations**:
- **Scatter Plot (Delivery Delay)**: Correlation analysis with color-coded order quantities
- **Scatter Plot (Manufacturing Delay)**: Alternative delay metric analysis
- **Hexbin Plot**: Density visualization for overlapping points
- **Box Plot**: Order quantities grouped by delay categories (Early, On Time, Slight Delay, Major Delay)

#### 4.3 Key Metrics
- Correlation coefficients for both delay types
- Statistical summary by delay category

#### 4.4 Output
- Visualization saved to: `plots/03_delivery_delays_vs_order_quantities.png`
- Correlation values and category statistics printed

---

### Step 5: Task 4 - Visualize Trend of Order Quantities Over Lead Time

#### 5.1 Objective
Understand how order quantities vary with lead time to optimize inventory planning.

#### 5.2 Methodology
Created comprehensive 2x2 subplot analysis:
- **Scatter Plot with Trend Line**: Linear regression fit showing overall trend
- **Line Plot**: Average order quantities grouped by lead time values
- **Heatmap**: 2D density visualization using binned lead time and order quantities
- **Violin Plot**: Distribution shapes across lead time ranges (Very Short, Short, Medium, Long, Very Long)

#### 5.3 Analysis
- Calculates correlation between lead time and order quantities
- Shows average order quantities for each lead time value
- Identifies patterns in order behavior across different lead time ranges

#### 5.4 Output
- Visualization saved to: `plots/04_order_quantities_over_lead_time.png`
- Correlation coefficient and average order quantities by lead time printed

---

### Step 6: Task 5 - Visualize Product Type Grouped by Key Metrics

#### 6.1 Objective
Compare product types across critical business metrics to identify high-performing categories.

#### 6.2 Methodology
**Aggregation**:
- Group by Product type
- Sum: Revenue generated, Costs, Order quantities
- Mean: Stock levels

**Visualizations**:
- **4-Panel Bar Charts**: Individual metrics (Revenue, Costs, Stock Levels, Order Quantities)
- **Normalized Comparison Chart**: Side-by-side bars with normalized values (0-1 scale) for fair comparison

#### 6.3 Analysis
- Identifies product types with highest revenue
- Compares costs across product types
- Analyzes stock level efficiency
- Shows order volume by product type

#### 6.4 Output
- Visualizations saved to:
  - `plots/05_product_type_analysis.png`
  - `plots/05_product_type_comparison_normalized.png`
- Summary metrics table printed

---

### Step 7: Task 6 - Determine Average Lead Time for Orders

#### 7.1 Objective
Calculate and visualize lead time statistics to understand delivery performance.

#### 7.2 Methodology
**Statistics Calculated**:
- Mean, median, standard deviation
- Min, max values

**Visualizations**:
- **Histogram**: Distribution with mean and median reference lines
- **Box Plot**: Outlier detection and quartile visualization
- **Bar Chart by Product Type**: Average lead time comparison across products
- **Horizontal Bar Chart**: Top 10 suppliers ranked by average lead time

#### 7.3 Analysis
- Overall lead time performance
- Product type variations
- Supplier performance comparison

#### 7.4 Output
- Visualization saved to: `plots/06_average_lead_time_analysis.png`
- Lead time statistics and breakdowns printed

---

### Technical Implementation Details

#### Plotting Standards
- **Resolution**: 300 DPI for publication quality
- **Style**: Consistent seaborn-darkgrid theme with fallback options
- **Color Schemes**: 
  - Viridis for sequential data
  - Set2/Palette for categorical data
  - Custom color maps for specific visualizations
- **Figure Sizes**: Optimized for clarity (12x6 to 16x12 inches)

#### Data Processing
- Used pandas for all data manipulations
- Applied appropriate aggregation functions (sum, mean, count)
- Created derived columns for delay calculations
- Binned continuous variables for categorical analysis

#### File Organization
- All plots saved in `plots/` directory
- Naming convention: `##_descriptive_name.png`
- Notebook cells organized with markdown headers for each task

---

### Key Insights Summary

1. **Order Quantities Distribution**: Understanding central tendency and spread helps in inventory planning
2. **Top Suppliers**: Identifies key partners for relationship management
3. **Delivery Delays**: Correlation analysis reveals impact on order volumes
4. **Lead Time Trends**: Helps optimize ordering strategies
5. **Product Type Performance**: Guides product portfolio decisions
6. **Lead Time Analysis**: Enables supplier performance evaluation

---

### Libraries Used

- **pandas**: Data manipulation and analysis
- **numpy**: Numerical operations
- **matplotlib**: Plotting foundation
- **seaborn**: Statistical visualizations
- **scipy.stats**: Statistical tests and Q-Q plots

---

