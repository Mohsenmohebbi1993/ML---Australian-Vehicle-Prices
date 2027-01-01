# ML - Australian Vehicle Prices

Dataset:
https://www.kaggle.com/code/rewidashabaanmohamed/machine-learning/notebook

The Australian Vehicle Prices dataset contains approximately 36,000 records and 19 features (columns). It is used for automotive market analysis, feature engineering, and building regression models to predict vehicle prices.

### Key Dataset Features (Schema)

| Column | Description |
| :--- | :--- |
| Brand | Vehicle manufacturer (e.g., Toyota or Mazda). |
| Year | Year of manufacture. |
| Model | Vehicle model; may contain high categorical cardinality. |
| Car/Suv | General vehicle category (e.g., Car or SUV). |
| Title | Advertisement title or description; may contain combined textual information. |
| UsedOrNew | Vehicle condition (e.g., Used or New). |
| Transmission | Gearbox type (e.g., Automatic or Manual). |
| Engine | Engine specifications; typically text-based including volume or engine type. |
| DriveType | Drivetrain type (e.g., Front-Wheel Drive, Rear-Wheel Drive, or AWD). |
| FuelType | Fuel type (e.g., Petrol, Diesel, Hybrid, or Electric). |
| FuelConsumption | Fuel consumption rate; precise units and format should be verified from actual data. |
| Kilometres | Vehicle mileage; typically in kilometers. |
| ColourExtInt | Exterior and interior color information; likely formatted as combined text. |
| Location | Location where the vehicle is offered or sold in Australia. |
| CylindersinEngine | Number of engine cylinders; sometimes stored as text or accompanied by engine size details. |
| BodyType | Body style (e.g., Sedan, Hatchback, or SUV). |
| Doors | Number of vehicle doors. |
| Seats | Vehicle seating capacity. |
| Price | Listed vehicle price; the target variable for regression analysis. |


The dataset presents challenges such as missing values, high-cardinality categorical variables, and outliers. Addressing these issues through preprocessing is an important part of preparing the data before training machine-learning models.

---

## 1. Read dataset and Basic Analysis 

Overview of data types, missing value distributions, and structural anomalies across all dataset columns prior to preprocessing.

