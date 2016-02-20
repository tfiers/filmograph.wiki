### Attributes of entities in tmdb and in our data model ###

Example data:  
https://api.themoviedb.org/3/movie/206647?api_key=xxx  
https://api.themoviedb.org/3/tv/1399?api_key=xxx  


tmdb `/movie`         | tmdb `/tv`           | our `screen_item`    | data_type 
----------------------|----------------------|----------------------|-----------
adult                 |                      |                      | bool      
backdrop_path         | backdrop_path        |                      | str       
belongs_to_collection |                      |                      | **dict**  
budget                |                      |                      | int       
                      | created_by           |                      | **list**  
                      | episode_run_time     |                      | **list**  
                      | first_air_date       |                      | str       
genres                | genres               |                      | **list**  
homepage              | homepage             |                      | str       
id                    | id                   | tmdb_id              | int       
imdb_id               |                      |                      | str       
                      | in_production        |                      | bool      
                      | languages            |                      | **list**  
                      | last_air_date        |                      | str       
                      | networks             |                      | **list**  
                      | number_of_episodes   |                      | int       
                      | number_of_seasons    |                      | int       
                      | origin_country       |                      | **list**  
original_language     | original_language    |                      | str       
                      | originial_name       |                      | str       
original_title        | *originial_name*     |                      | str       
overview              | overview             |                      | str       
popularity            | popularity           | popularity           | float     
poster_path           | poster_path          |                      | str       
production_companies  | production_companies |                      | **list**  
production_countries  |                      |                      | **list**  
release_date          |                      |                      | str       
revenue               |                      |                      | int       
runtime               |                      |                      | int       
                      | seasons              |                      | **list**  
spoken_languages      |                      |                      | **list**  
status                | status               |                      | str       
tagline               |                      |                      | str       
title                 | *name*               | title                | str       
                      | type                 |                      | str       
video                 |                      |                      | bool      
vote_average          | vote_average         | vote_average         | float     
vote_count            | vote_count           | vote_count           | int       

