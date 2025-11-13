Sports Tournament Database Project (SQL)

A complete SQL project that designs and analyzes a Sports Tournament Management System. The project includes full database schema creation, data insertion, and analytical queries to explore teams, players, venues, match results, and performance statistics.
This project demonstrates your skills in database design, SQL querying, joins, subqueries, aggregation, and data modeling.

Database Structure

The database uses a clean, normalized structure suitable for managing a sports league or tournament.

Tables & Purpose

TEAMS — Stores team details (team name, coach, city)
PLAYERS — Stores player details linked to teams
VENUES — Stadiums and their capacities
MATCHES — Matches played between two teams at a venue
SCORES — Team scores for each match

Key Relationships

PLAYERS.TEAM_ID → TEAMS.TEAM_ID
MATCHES.TEAM1_ID / TEAM2_ID → TEAMS.TEAM_ID
MATCHES.VENUE_ID → VENUES.VENUE_ID
SCORES.MATCH_ID → MATCHES.MATCH_ID

This ensures referential integrity and allows for strong analytical queries.

Analysis Performed

The project includes multiple SQL queries answering realistic tournament-related questions:

✔ Team-Based Analysis

List all teams and coaches
Count players in each team
Match fixtures with team names

✔ Player-Based Analysis

List all players and their roles
Filter players by role (e.g., Bowlers)
Age-based sorting

✔ Match & Score Analysis

Winner determination based on runs
Highest scoring teams
Average runs per team
Matches with total runs > 300
Top 3 team performances

✔ Venue Analysis

Most used venues
Venue capacity and match distribution

These queries demonstrate mastery over JOINs, GROUP BY, HAVING, ORDER BY, subqueries, and aggregate functions.
