# Rilway_Management_System

feat: implement CLI-based railway management system

A terminal-based railway management system built with Python and MySQL.

Features:
- Secure login (username/password authentication)
- Database auto-initialization using mysql.connector
- CRUD operations on train and passenger tables
- Ticket reservation with pricing for 5 classes:
  Tier1 (₹7000), Tier2 (₹5500), Tier3 (₹4000),
  Sleeper (₹2500), General (₹300)
- PNR-based status tracking and ticket cancellation
- Interactive menu-driven navigation