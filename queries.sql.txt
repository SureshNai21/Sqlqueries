use netflix_sql;

SELECT * FROM netflix_titles;

SHOW TABLES;

select title from netflix_titles;

select distinct type from netflix_titles;

select count(*) from netflix_titles;

select * from netflix_titles where type="movie";

select * from netflix_titles where type="TV show";

select * from netflix_titles where release_year > 2015;

select * from netflix_titles order by release_year desc;

select * from netflix_titles limit 10;

select count(*) from netflix_titles where type="movie";

select * from netflix_titles where country="India";

select * from netflix_titles where country="united states";

select * from netflix_titles where title like "A%";

select * from netflix_titles where title like "%s";

select * from netflix_titles where title like "%love%";

select * from netflix_titles where rating="PG";

select * from netflix_titles where release_year between 2010 and 2015;

select * from netflix_titles where country != "India";

select * from netflix_titles where director IS null;

SELECT * FROM netflix_titles WHERE cast IS NOT NULL;

select type,count(*) from netflix_titles group by type;

select rating , count(*) from netflix_titles group by rating;

select release_year , count(*) from netflix_titles group by release_year;

select max(release_year) from netflix_titles;

select min(release_year) from netflix_titles;

select * from netflix_titles where type='movie' and release_year>2018;

select country , count(*) from netflix_titles group by country;

select country , count(*) from netflix_titles group by country having count(*) > 10;

select count(distinct director) from netflix_titles;

select count(distinct listed_in) from netflix_titles;
-- SELECT YEAR(date_added) FROM netflix_titles;

-- SELECT MONTH(date_added) FROM netflix_titles;

-- select * from netflix_titles where year(date_added) > 2020;

-- SELECT * FROM netflix_titles ORDER BY date_added DESC;

-- SELECT YEAR(date_added), COUNT(*)
-- FROM netflix_titles
-- GROUP BY YEAR(date_added);

-- SELECT * FROM netflix_titles WHERE MONTH(date_added) = 1;

select type,count(*) as total_shows ,
min(release_year) as min_year,
max(release_year) as max_year,
avg(release_year) as avg_year from netflix_titles 
group by type ;

select
sum(case when type="movie" then 1 else 0 end) as type_movie,
sum(case when type="TV show" then 1 else 0 end) as type_TV
from netflix_titles;

select 
sum(case when country="india" then 1 else 0 end) as show_in_india,
sum(case when country="United States" then 1 else 0 end ) as show_in_US,
sum(case when country="United kingdom" then 1 else 0 end) as show_in_UK
from netflix_titles;

select
sum(case when release_year > 2015 then 1 else 0 end) as after_2015,
sum(case when release_year <=2015 then 1 else 0 end) as before_2015
from netflix_titles;

SELECT 
SUM(CASE WHEN rating = 'PG' THEN 1 ELSE 0 END) AS PG_count,
SUM(CASE WHEN rating = 'TV-MA' THEN 1 ELSE 0 END) AS TV_MA_count,
SUM(CASE WHEN rating = 'R' THEN 1 ELSE 0 END) AS R_count
FROM netflix_titles;

SELECT 
YEAR(date_added) AS year_added,
COUNT(*) AS total
FROM netflix_titles
GROUP BY YEAR(date_added)
ORDER BY year_added; -- 

SELECT 
SUM(CASE WHEN listed_in LIKE '%Drama%' THEN 1 ELSE 0 END) AS Drama_count,
SUM(CASE WHEN listed_in LIKE '%Comedy%' THEN 1 ELSE 0 END) AS Comedy_count,
SUM(CASE WHEN listed_in LIKE '%Action%' THEN 1 ELSE 0 END) AS Action_count
FROM netflix_titles;

SELECT 
SUM(CASE WHEN director IS NULL THEN 1 ELSE 0 END) AS no_director,
SUM(CASE WHEN director IS NOT NULL THEN 1 ELSE 0 END) AS has_director
FROM netflix_titles;

SELECT 
SUM(CASE WHEN duration LIKE '%min%' THEN 1 ELSE 0 END) AS movies,
SUM(CASE WHEN duration LIKE '%Season%' THEN 1 ELSE 0 END) AS tv_shows
FROM netflix_titles;

SELECT 
SUM(CASE WHEN MONTH(date_added) = 1 THEN 1 ELSE 0 END) AS January,
SUM(CASE WHEN MONTH(date_added) = 2 THEN 1 ELSE 0 END) AS February,
SUM(CASE WHEN MONTH(date_added) = 3 THEN 1 ELSE 0 END) AS March
FROM netflix_titles; -- 

SELECT 
SUM(CASE WHEN title LIKE 'A%' THEN 1 ELSE 0 END) AS A_titles,
SUM(CASE WHEN title LIKE 'B%' THEN 1 ELSE 0 END) AS B_titles,
SUM(CASE WHEN title LIKE 'C%' THEN 1 ELSE 0 END) AS C_titles
FROM netflix_titles;

SELECT country, COUNT(*) AS total
FROM netflix_titles
GROUP BY country
ORDER BY total DESC;
 
 SELECT release_year, COUNT(*) AS total
FROM netflix_titles
GROUP BY release_year
ORDER BY total DESC
LIMIT 5;

SELECT 
SUM(CASE WHEN LOWER(description) LIKE '%love%' THEN 1 ELSE 0 END) AS love_count,
SUM(CASE WHEN LOWER(description) LIKE '%life%' THEN 1 ELSE 0 END) AS life_count
FROM netflix_titles;

SELECT 
SUM(CASE WHEN MOD(release_year,2) = 0 THEN 1 ELSE 0 END) AS even_years,
SUM(CASE WHEN MOD(release_year,2) = 1 THEN 1 ELSE 0 END) AS odd_years
FROM netflix_titles;

SELECT 
SUM(CASE WHEN release_year < 2000 THEN 1 ELSE 0 END) AS before_2000,
SUM(CASE WHEN release_year BETWEEN 2000 AND 2015 THEN 1 ELSE 0 END) AS between_2000_2015,
SUM(CASE WHEN release_year > 2015 THEN 1 ELSE 0 END) AS after_2015
FROM netflix_titles;

SELECT COUNT(DISTINCT director) AS total_directors
FROM netflix_titles;

SELECT COUNT(*) AS multiple_genres
FROM netflix_titles
WHERE listed_in LIKE '%,%';

SELECT 
type,
ROUND(AVG(release_year),2) AS avg_release_year
from netflix_titles
GROUP BY type;

SELECT 
SUM(CASE WHEN country LIKE '%India%' THEN 1 ELSE 0 END) AS india_count,
SUM(CASE WHEN country LIKE '%United%' THEN 1 ELSE 0 END) AS united_count
FROM netflix_titles;

