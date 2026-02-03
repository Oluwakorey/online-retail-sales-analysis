# online-retail-sales-analysis
Exploratory data analysis on online retail data to identify best-selling products and peak sales periods
{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": 1,
   "id": "2719bc1a-5878-4b44-9154-336aa8d2e0da",
   "metadata": {},
   "outputs": [],
   "source": [
    "import pandas as pd\n",
    "import matplotlib.pyplot as plt"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 2,
   "id": "ca194b53-0da1-4e65-b9d2-34c48bd85445",
   "metadata": {},
   "outputs": [],
   "source": [
    "#load dataset\n",
    "df = pd.read_csv (\"OnlineRetail.csv\", encoding=\"ISO-8859-1\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 18,
   "id": "b19ca0da-b65e-4dd0-94cd-90169368cd6e",
   "metadata": {},
   "outputs": [
    {
     "data": {
      "text/html": [
       "<div>\n",
       "<style scoped>\n",
       "    .dataframe tbody tr th:only-of-type {\n",
       "        vertical-align: middle;\n",
       "    }\n",
       "\n",
       "    .dataframe tbody tr th {\n",
       "        vertical-align: top;\n",
       "    }\n",
       "\n",
       "    .dataframe thead th {\n",
       "        text-align: right;\n",
       "    }\n",
       "</style>\n",
       "<table border=\"1\" class=\"dataframe\">\n",
       "  <thead>\n",
       "    <tr style=\"text-align: right;\">\n",
       "      <th></th>\n",
       "      <th>InvoiceNo</th>\n",
       "      <th>StockCode</th>\n",
       "      <th>Description</th>\n",
       "      <th>Quantity</th>\n",
       "      <th>InvoiceDate</th>\n",
       "      <th>UnitPrice</th>\n",
       "      <th>CustomerID</th>\n",
       "      <th>Country</th>\n",
       "    </tr>\n",
       "  </thead>\n",
       "  <tbody>\n",
       "    <tr>\n",
       "      <th>0</th>\n",
       "      <td>536365</td>\n",
       "      <td>85123A</td>\n",
       "      <td>WHITE HANGING HEART T-LIGHT HOLDER</td>\n",
       "      <td>6</td>\n",
       "      <td>12/1/2010 8:26</td>\n",
       "      <td>2.55</td>\n",
       "      <td>17850.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>1</th>\n",
       "      <td>536365</td>\n",
       "      <td>71053</td>\n",
       "      <td>WHITE METAL LANTERN</td>\n",
       "      <td>6</td>\n",
       "      <td>12/1/2010 8:26</td>\n",
       "      <td>3.39</td>\n",
       "      <td>17850.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>2</th>\n",
       "      <td>536365</td>\n",
       "      <td>84406B</td>\n",
       "      <td>CREAM CUPID HEARTS COAT HANGER</td>\n",
       "      <td>8</td>\n",
       "      <td>12/1/2010 8:26</td>\n",
       "      <td>2.75</td>\n",
       "      <td>17850.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>3</th>\n",
       "      <td>536365</td>\n",
       "      <td>84029G</td>\n",
       "      <td>KNITTED UNION FLAG HOT WATER BOTTLE</td>\n",
       "      <td>6</td>\n",
       "      <td>12/1/2010 8:26</td>\n",
       "      <td>3.39</td>\n",
       "      <td>17850.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>4</th>\n",
       "      <td>536365</td>\n",
       "      <td>84029E</td>\n",
       "      <td>RED WOOLLY HOTTIE WHITE HEART.</td>\n",
       "      <td>6</td>\n",
       "      <td>12/1/2010 8:26</td>\n",
       "      <td>3.39</td>\n",
       "      <td>17850.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>...</th>\n",
       "      <td>...</td>\n",
       "      <td>...</td>\n",
       "      <td>...</td>\n",
       "      <td>...</td>\n",
       "      <td>...</td>\n",
       "      <td>...</td>\n",
       "      <td>...</td>\n",
       "      <td>...</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>95</th>\n",
       "      <td>536378</td>\n",
       "      <td>22352</td>\n",
       "      <td>LUNCH BOX WITH CUTLERY RETROSPOT</td>\n",
       "      <td>6</td>\n",
       "      <td>12/1/2010 9:37</td>\n",
       "      <td>2.55</td>\n",
       "      <td>14688.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>96</th>\n",
       "      <td>536378</td>\n",
       "      <td>21212</td>\n",
       "      <td>PACK OF 72 RETROSPOT CAKE CASES</td>\n",
       "      <td>120</td>\n",
       "      <td>12/1/2010 9:37</td>\n",
       "      <td>0.42</td>\n",
       "      <td>14688.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>97</th>\n",
       "      <td>536378</td>\n",
       "      <td>21975</td>\n",
       "      <td>PACK OF 60 DINOSAUR CAKE CASES</td>\n",
       "      <td>24</td>\n",
       "      <td>12/1/2010 9:37</td>\n",
       "      <td>0.55</td>\n",
       "      <td>14688.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>98</th>\n",
       "      <td>536378</td>\n",
       "      <td>21977</td>\n",
       "      <td>PACK OF 60 PINK PAISLEY CAKE CASES</td>\n",
       "      <td>24</td>\n",
       "      <td>12/1/2010 9:37</td>\n",
       "      <td>0.55</td>\n",
       "      <td>14688.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>99</th>\n",
       "      <td>536378</td>\n",
       "      <td>84991</td>\n",
       "      <td>60 TEATIME FAIRY CAKE CASES</td>\n",
       "      <td>24</td>\n",
       "      <td>12/1/2010 9:37</td>\n",
       "      <td>0.55</td>\n",
       "      <td>14688.0</td>\n",
       "      <td>United Kingdom</td>\n",
       "    </tr>\n",
       "  </tbody>\n",
       "</table>\n",
       "<p>100 rows × 8 columns</p>\n",
       "</div>"
      ],
      "text/plain": [
       "   InvoiceNo StockCode                          Description  Quantity  \\\n",
       "0     536365    85123A   WHITE HANGING HEART T-LIGHT HOLDER         6   \n",
       "1     536365     71053                  WHITE METAL LANTERN         6   \n",
       "2     536365    84406B       CREAM CUPID HEARTS COAT HANGER         8   \n",
       "3     536365    84029G  KNITTED UNION FLAG HOT WATER BOTTLE         6   \n",
       "4     536365    84029E       RED WOOLLY HOTTIE WHITE HEART.         6   \n",
       "..       ...       ...                                  ...       ...   \n",
       "95    536378     22352    LUNCH BOX WITH CUTLERY RETROSPOT          6   \n",
       "96    536378     21212      PACK OF 72 RETROSPOT CAKE CASES       120   \n",
       "97    536378     21975       PACK OF 60 DINOSAUR CAKE CASES        24   \n",
       "98    536378     21977   PACK OF 60 PINK PAISLEY CAKE CASES        24   \n",
       "99    536378     84991          60 TEATIME FAIRY CAKE CASES        24   \n",
       "\n",
       "       InvoiceDate  UnitPrice  CustomerID         Country  \n",
       "0   12/1/2010 8:26       2.55     17850.0  United Kingdom  \n",
       "1   12/1/2010 8:26       3.39     17850.0  United Kingdom  \n",
       "2   12/1/2010 8:26       2.75     17850.0  United Kingdom  \n",
       "3   12/1/2010 8:26       3.39     17850.0  United Kingdom  \n",
       "4   12/1/2010 8:26       3.39     17850.0  United Kingdom  \n",
       "..             ...        ...         ...             ...  \n",
       "95  12/1/2010 9:37       2.55     14688.0  United Kingdom  \n",
       "96  12/1/2010 9:37       0.42     14688.0  United Kingdom  \n",
       "97  12/1/2010 9:37       0.55     14688.0  United Kingdom  \n",
       "98  12/1/2010 9:37       0.55     14688.0  United Kingdom  \n",
       "99  12/1/2010 9:37       0.55     14688.0  United Kingdom  \n",
       "\n",
       "[100 rows x 8 columns]"
      ]
     },
     "execution_count": 18,
     "metadata": {},
     "output_type": "execute_result"
    }
   ],
   "source": [
    "df.head(100)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 5,
   "id": "d1b42281-e970-4e1f-9a87-ec02f6b36d0c",
   "metadata": {},
   "outputs": [],
   "source": [
    "df_uk = df[df[\"Country\"] == \"United Kingdom\"].copy()"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 10,
   "id": "9d84b782-d8d1-4206-8ef0-db2b4a5bffd0",
   "metadata": {},
   "outputs": [],
   "source": [
    "df_uk = df_uk[~df_uk[\"InvoiceNo\"].astype(str).str.startswith(\"C\")]"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 13,
   "id": "287bb369-47cc-487f-a6d4-f60ec4e13ab4",
   "metadata": {},
   "outputs": [],
   "source": [
    "df_uk[\"InvoiceDate\"] = pd.to_datetime(df_uk[\"InvoiceDate\"])\n",
    "df_uk[\"Quantity\"] = pd.to_numeric(df_uk[\"Quantity\"])\n",
    "df_uk[\"UnitPrice\"] = pd.to_numeric(df_uk[\"UnitPrice\"])"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 14,
   "id": "4e29c047-12f3-4ffe-9240-ee769cf7b626",
   "metadata": {},
   "outputs": [],
   "source": [
    "df_uk[\"TotalSales\"] = df_uk[\"Quantity\"] * df_uk[\"UnitPrice\"]"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 19,
   "id": "c20a87a8-6d91-45e5-8f97-bc26c541852f",
   "metadata": {},
   "outputs": [
    {
     "data": {
      "text/plain": [
       "0      15.30\n",
       "1      20.34\n",
       "2      22.00\n",
       "3      20.34\n",
       "4      20.34\n",
       "       ...  \n",
       "115     2.55\n",
       "116    16.50\n",
       "117     5.07\n",
       "118     1.95\n",
       "119     4.20\n",
       "Name: TotalSales, Length: 100, dtype: float64"
      ]
     },
     "execution_count": 19,
     "metadata": {},
     "output_type": "execute_result"
    }
   ],
   "source": [
    "df_uk[\"TotalSales\"].head(100)"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 20,
   "id": "e8677065-0ee3-4a0f-8dfd-8271e73c30fa",
   "metadata": {},
   "outputs": [
    {
     "data": {
      "text/plain": [
       "Description\n",
       "PAPER CRAFT , LITTLE BIRDIE            80995\n",
       "MEDIUM CERAMIC TOP STORAGE JAR         77036\n",
       "WORLD WAR 2 GLIDERS ASSTD DESIGNS      49526\n",
       "JUMBO BAG RED RETROSPOT                44268\n",
       "WHITE HANGING HEART T-LIGHT HOLDER     35744\n",
       "                                       ...  \n",
       "CREAM HEART CARD HOLDER                 8187\n",
       "ROSES REGENCY TEACUP AND SAUCER         8129\n",
       "HAND OVER THE CHOCOLATE   SIGN          8080\n",
       "JUMBO BAG SCANDINAVIAN BLUE PAISLEY     7920\n",
       "HAND WARMER OWL DESIGN                  7898\n",
       "Name: Quantity, Length: 100, dtype: int64"
      ]
     },
     "execution_count": 20,
     "metadata": {},
     "output_type": "execute_result"
    }
   ],
   "source": [
    "top_quantity = (\n",
    "    df_uk.groupby(\"Description\")[\"Quantity\"]\n",
    "    .sum()\n",
    "    .sort_values(ascending=False)\n",
    "    .head(100)\n",
    ")\n",
    "\n",
    "top_quantity"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 21,
   "id": "fdc5b2c3-5286-4c4a-ba0f-7217592472d0",
   "metadata": {},
   "outputs": [
    {
     "data": {
      "text/plain": [
       "Description\n",
       "DOTCOM POSTAGE                         206248.77\n",
       "PAPER CRAFT , LITTLE BIRDIE            168469.60\n",
       "REGENCY CAKESTAND 3 TIER               142273.29\n",
       "WHITE HANGING HEART T-LIGHT HOLDER     100497.72\n",
       "PARTY BUNTING                           93658.53\n",
       "                                         ...    \n",
       "HOME BUILDING BLOCK WORD                16102.07\n",
       "GARDENERS KNEELING PAD KEEP CALM        16020.45\n",
       "HOMEMADE JAM SCENTED CANDLES            15877.95\n",
       "KNITTED UNION FLAG HOT WATER BOTTLE     15837.79\n",
       "SMALL POPCORN HOLDER                    15824.40\n",
       "Name: TotalSales, Length: 100, dtype: float64"
      ]
     },
     "execution_count": 21,
     "metadata": {},
     "output_type": "execute_result"
    }
   ],
   "source": [
    "top_revenue = (\n",
    "    df_uk.groupby(\"Description\")[\"TotalSales\"]\n",
    "    .sum()\n",
    "    .sort_values(ascending=False)\n",
    "    .head(100)\n",
    ")\n",
    "\n",
    "top_revenue"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 22,
   "id": "4a2ea21a-009f-4047-a061-b20319b732f2",
   "metadata": {},
   "outputs": [
    {
     "data": {
      "text/plain": [
       "Hour\n",
       "6           4.250\n",
       "7       11124.580\n",
       "8      186997.630\n",
       "9      823542.291\n",
       "10    1177378.341\n",
       "11    1032975.870\n",
       "12    1218362.020\n",
       "13    1061984.840\n",
       "14     966658.961\n",
       "15    1197352.500\n",
       "16     693550.060\n",
       "17     429023.021\n",
       "18     140364.220\n",
       "19      44846.620\n",
       "20      18932.760\n",
       "Name: TotalSales, dtype: float64"
      ]
     },
     "execution_count": 22,
     "metadata": {},
     "output_type": "execute_result"
    }
   ],
   "source": [
    "df_uk[\"Hour\"] = df_uk[\"InvoiceDate\"].dt.hour\n",
    "\n",
    "sales_by_hour = (\n",
    "    df_uk.groupby(\"Hour\")[\"TotalSales\"]\n",
    "    .sum()\n",
    ")\n",
    "\n",
    "sales_by_hour"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "28e31d62-b864-4643-8074-55b493de17de",
   "metadata": {},
   "outputs": [],
   "source": []
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.13.9"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
