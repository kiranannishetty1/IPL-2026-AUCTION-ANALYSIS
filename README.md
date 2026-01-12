# 📊 IPL 2026 Auction Analysis – SQL Queries

## 📌 Overview
This repository contains SQL queries used to generate insights and visuals for the IPL 2026 Auction Analysis dashboard.
All queries are written directly on the raw auction dataset (IPL.xlsx) and are fully reproducible.

---

## 🗄️ Dataset Description
Source file: IPL.xlsx

### Columns Used
- team – IPL franchise name  
- player – Player name  
- country – Player nationality  
- role – Player role (Batsman, Bowler, All-Rounder, WK)  
- base_price – Player base price  
- final_price – Final bid / trade price  
- buy_type – Bought / Retained / Traded / Unsold  

---

## 🏗️ Table Creation

```sql
CREATE TABLE ipl_auction_2026 (
    team VARCHAR(50),
    player VARCHAR(100),
    country VARCHAR(50),
    role VARCHAR(30),
    base_price BIGINT,
    final_price BIGINT,
    buy_type VARCHAR(20)
);
```

---

## 💰 Total Auction Spend

```sql
SELECT 
    SUM(final_price) AS total_spent
FROM ipl_auction_2026
WHERE buy_type IN ('Bought', 'Retained');
```

---

## 📈 Purse Utilization Percentage

```sql
SELECT 
    ROUND(SUM(final_price) * 100.0 / 4300500000, 2) AS spend_percentage
FROM ipl_auction_2026
WHERE buy_type IN ('Bought', 'Retained');
```

---

## 🏏 Team-wise Amount Spent

```sql
SELECT
    team,
    SUM(final_price) AS amount_spent
FROM ipl_auction_2026
WHERE buy_type IN ('Bought', 'Retained')
GROUP BY team
ORDER BY amount_spent DESC;
```

---

## 🇮🇳 Indian vs Overseas Player Count

```sql
SELECT
    CASE 
        WHEN country = 'India' THEN 'Indian'
        ELSE 'Overseas'
    END AS player_type,
    COUNT(*) AS total_players
FROM ipl_auction_2026
WHERE buy_type IN ('Bought', 'Retained')
GROUP BY player_type;
```

---

## 🧩 Team-wise Player Role Distribution

```sql
SELECT
    team,
    role,
    COUNT(*) AS player_count
FROM ipl_auction_2026
WHERE buy_type IN ('Bought', 'Retained')
GROUP BY team, role
ORDER BY team;
```

---

## 🌍 Players Bought by Country

```sql
SELECT
    country,
    COUNT(*) AS players_bought
FROM ipl_auction_2026
WHERE buy_type IN ('Bought', 'Retained')
GROUP BY country
ORDER BY players_bought DESC;
```

---

## 💵 Indian vs Foreign Spend Comparison

```sql
SELECT
    CASE 
        WHEN country = 'India' THEN 'Indian Players'
        ELSE 'Foreign Players'
    END AS category,
    SUM(final_price) AS total_spend
FROM ipl_auction_2026
WHERE buy_type IN ('Bought', 'Retained')
GROUP BY category;
```

---

## ⭐ Top 10 Most Expensive Players

```sql
SELECT
    player,
    team,
    role,
    final_price
FROM ipl_auction_2026
WHERE buy_type IN ('Bought', 'Retained')
ORDER BY final_price DESC
LIMIT 10;
```

---

## 🎯 Team Auction Success Rate

```sql
SELECT
    team,
    ROUND(
        COUNT(CASE WHEN buy_type IN ('Bought','Retained') THEN 1 END) 
        * 100.0 / COUNT(*),
        2
    ) AS success_rate
FROM ipl_auction_2026
GROUP BY team;
```

---

## 👤 Author
Kiran Kumar Annishetty 
BI Analyst | SQL | Power BI | Excel
