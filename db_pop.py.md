`anime\scripts\db_pop.py` contains a `DBPopulate` class which contains some global variables and several functions related to populating the anime database by scraping the [Jikan API](https://docs.api.jikan.moe "Jikan REST API v4 Docs").

## DBPopulate.\_\_init\_\_ (global variables)
`self.base_top_api_url`= the URL of the ["getTopAnime" endpoint](https://docs.api.jikan.moe/#tag/top/operation/getTopAnime "Jikan REST API v4 Docs") on the Jikan API. Used in the `DBPopulate.initialPopulation` function.
`https://api.jikan.moe/v4/top/anime/?filter=bypopularity`

`self.base_airing_api_url`= the URL of the ["getAnimeSearch" endpoint](https://docs.api.jikan.moe/#tag/anime/operation/getAnimeSearch "Jikan REST API v4 Docs") on the Jikan API, with a parameter to search for airing anime. Used in the `DBPopulate.updateAiringAnime` function.
`https://api.jikan.moe/v4/anime?status=airing`

`self.our_airing_anime` = a set used to store MyAnimeList IDs of anime which, according to ***our database***, have a status of `Currently Airing`. Used in the `DBPopulate.updateAiringAnime` function.

`self.their_airing_anime` = a set used to store MyAnimeList IDs of anime which, according to ***the Jikan API***, have a status of `Currently Airing`. Used in the `DBPopulate.updateAiringAnime` function.

`self.inappropriate_ratings`: a list of ratings which are considered not school appropriate

`self.inappropriate_genres`: a list of genres which are considered not school appropriate

`self.response` = Initially `None`. Used to store a response from the Jikan API.


## DBPopulate.requestAPI
### Parameters
`api_url` = any API URL.
### What it does
This function makes a request to the given `api_url`, converts the JSON response to a Python dictionary, and stores it in `self.response`.

## DBPopulate.addAnime

This function adds a single anime from the Jikan API to our database.

### Parameters
`anime_instance`: a Python dictionary that represents a single anime from the Jikan API. The `DBPopulate.initialPopulation` and `DBPopulate.updateAiringAnime` functions automatically break up a Jikan API response into the correct format needed for this parameter.

Example of the format needed for this parameter:
```
{
	"mal_id":  21,
	"url":  "https://myanimelist.net/anime/21/One_Piece",

	...

	"title":  "One Piece",
	"title_english":  "One Piece",
	"title_japanese":  "ONE PIECE",

	...
	
}
```

### What it does

Based on the anime instance `anime_instance`, this function will:

* Get the anime title and store it in `my_anime_name`.

* Decide if we are not going to add the anime to our database by checking the following criteria
	* If the rating of the anime is in `self.inappropriate_ratings`, it will move onto the next anime.
	* If any of the genres of the anime are in `self.inappropriate_genres`, it will move onto the next anime
		* Also, we store the names of all the genres of the anime in a list called `genre_list` for later
	* If the anime has less than 5000 MyAnimeList "members", it will move onto the next anime. 

* Get the "aired from" and "aired to" dates of the anime, if any, and store them in `my_from_date` and `my_to_date` respectively.

* Based upon the `my_from_date`, calculate the season in the form of `(time of year) (year)`, and store it in `my_season`.
	* January, February, March = `Winter`
	* April, May, June = `Spring`
	* July, August, September = `Summer`
	* October, November, December = `Fall`
	* Example:
		* `my_from_date` = `1776-07-04`
		* `my_season` = `Summer 1776`
	* If no month is available in `my_from_date`, then `my_season` will become `None`.

* Check if an `Anime` object with an `anime_name` of the name stored in`my_anime_name` exists.
	* If yes, update the following information about the `Anime` based on the API response:
		* `mal_id`
		* `anime_name`
		* `media_type`
		* `image_url`
		* `small_image_url`
		* `large_image_url`
		* `trailer_youtube_url`
		* `episodes`
		* `status`
		* `aired_from`
		* `aired_to`
		* `summary`
		* `season`
	* If no, create a new `Anime` object and update the same fields as above based on the API response.
	
* Then, do the genre procedure:
	* For each genre name in `genre_list` (we made this list all the way at the beginning when we were deciding if the genres were school appropriate):
		* Check if a `Genre` object with `genre` as the given genre name exists.
			* If yes, simply print that it already exists.
			* If no, create a new `Genre` object where `genre` is the given genre name.
		* Associate the either already-existing or newly-created `Genre` object with the previously mentioned `Anime` object.

* Lastly, do the studio procedure (It is exactly the same as the genre procedure but with studio names and `Studio` objects):
	* Initialize a list called `studio_list`.
	* Append all genre names in `anime_instance["studios"]` to this list.
	* For each genre name in `studio_list`:
		* Check if a `Studio` object with `studio` as the given studio name exists.
			* If yes, simply print that it already exists.
			* If no, create a new `Studio` object where `studio` is the given studio name.
		* Associate the either already-existing or newly-created `Studio` object with the previously mentioned `Anime` object.

## DBPopulate.initialPopulation

This function adds many anime from the Jikan API ["getTopAnime" endpoint](https://docs.api.jikan.moe/#tag/top/operation/getTopAnime "Jikan REST API v4 Docs") to our database, using the `DBPopulate.addAnime` function. It is meant to be run one time to initially fill our database with anime.

### Parameters
`pages` (default: `5`) : an integer which represents how many pages of anime in the API will be added. Each page on the Jikan API contains 25 anime. (Just because a page is added does not mean 25 anime will be added - an anime may not be school appropriate or popular enough.)

`min_characters` (default: `10`): minimum amount of characters to associate with the anime, if `add_characters` is `True`.

`min_side_characters` (default: `5`): minimum amount of side characters to associate with the anime, if `add_characters` is `True`.

`add_characters` (default: `False`): will create characters/associate characters to anime if `True`. **Warning: adding characters will take 25 times as long as not adding them, because you will need to do 1 API request per anime.**

### What it does
* For `page_num` in `range(1,pages+1)`:
	* Initialize a variable `api_url` by adding `f"&page={page_num}"` to the end of `self.base_top_api_url`.
		* Example: `https://api.jikan.moe/v4/top/anime/?filter=bypopularity&page_num=123`
	* Call `self.requestAPI(api_url)`.
	* For every anime instance in `self.response` (which was filled by the above call to `self.requestAPI`):
		* Call `self.addAnime` with the anime instance as the parameter.
* If `add_characters` is `True`:
	* Call `self.noCharacterAnime` with the given `min_characters` and `min_side_characters`.

## DBPopulate.updateAiringAnime

This function updates anime with a status of `Currently Airing`, according to the ["getAnimeSearch" endpoint](https://docs.api.jikan.moe/#tag/anime/operation/getAnimeSearch "Jikan REST API v4 Docs") of the Jikan API. In theory, only current airing anime will have crucial information about them change, which is why we only focus on those. This function is meant to be run periodically to keep anime in the database up to date.

### Parameters
`min_characters` (default: `10`): minimum amount of characters to associate with the anime, if `add_characters` is `True`.

`min_side_characters` (default: `5`): minimum amount of side characters to associate with the anime, if `add_characters` is `True`.

`add_characters` (default: `False`): will create characters/associate characters to anime if `True`. **Warning: adding characters will take 25 times as long as not adding them, because you will need to do 1 API request per anime.**


### What it does
* Collect all `mal_id`s corresponding to anime *in our database* which have a status of `Currently Airing`, and store them inside `self.our_airing_anime`.

* Call `self.requestAPI(self.base_airing_api_url)`, in order to see how many pages of airing anime are available. Store the number of pages in `page_count`.

* For each page number from 1 to `page_count`:
	* Make a request to the `api_url` `f"{self.base_airing_api_url}&page={page_num}"`using `self.requestAPI`.
		* Example:  `https://api.jikan.moe/v4/anime?status=airing&page=123`
	* For every anime instance in `self.response` (which is populated by `self.requestAPI` in the above step):
		* Call `self.addAnime` for the given anime instance.
		* Add the `mal_id` of the given anime instance to `self.their_airing_anime`.
		* If  the`add_characters` parameter is `True`:
			* Run `self.updateCharacters` with all the anime which were just added above.

* Make a set `wrong_anime` which has the MAL ID of every anime that our database says is `Currently Airing`, but that the new data we just pulled does not (based upon `self.our_airing_anime` and `self.their_airing_anime`, which are filled earlier in the function).
	* This would be every anime that we are saying is airing when it is actually not. 
* For every ID in `wrong_anime`:
	* Set the status of each corresponding anime to `Finished Airing`.
* Clear `self.our_airing_anime` and `self.their_airing_anime` so they can be filled up again in the future.


## DBPopulate.noCharacterAnime

This function simply calls `self.updateCharacters` with the `anime_set` parameter as a set of every anime which has no characters associated with it. It has all the same parameters as`self.updateCharacters` except `anime_set`.

Essentially, this function adds characters to all anime which don't have any.

## DBPopulate.updateCharacters

This function checks a set of `Anime` objects in our database against the Jikan API, to see if any new characters need to be created and/or associated with the `Anime` objects through the `anime_characters` attribute.

### Parameters
`anime_set` (set):  should include `Anime` objects which need to be checked.

`min_characters` (default: `10`): minimum amount of characters to associate with the anime

`min_side_characters` (default: `5`): minimum amount of side characters to associate with the anime

### What it does

* For each anime in `anime_set`:
	* Put its MAL ID as the variable `my_mal_id` and call `self.requestAPI(f"https://api.jikan.moe/v4/anime/{my_mal_id}/characters)`
		* (essentially - request the API endpoint for that anime's characters and store the response in `self.response`)
	* Make a new empty dictionary called `supporting_index_favorites`
	
	* For each character in the API response:
		* If the character is a main character (i.e. `role == "Main"`), call `self.addCharacter` with the character and `my_mal_id`.
			* Essentially, this adds all main characters to the anime. Main characters will always be added.
		* If the character is a side character (i.e. `role == "Supporting"`), create a key value pair in `supporting_index_favorites` in the format of `(insert index here): (insert favorites here)` 
			* Example: The side character "Luffy, Monkey D." is listed third in the API response, and has `129131` favorites. (I know he's not a side character it's just an example.) A key value pair `2: 129131` will be appended to `supporting_index_favorites`.

	* Sort the key value pairs in `supporting_index_favorites` in descending (greatest to least) order of favorites and store it in a new dictionary `sorted_supporting_index_favorites`.
	* Determine the amount of side characters to add and store the number in `side_characters`
		* It will be based on how many main characters were added, and the `min_characters` and `min_side_characters` parameters.
	* Create a new list called `side_characters_to_add` which includes the first `side_characters` indices in the `sorted_supporting_index_favorites` dictionary.
		* Example: if `side_characters == 5`, then the 5 most popular side characters in the anime will have their index in the API response be added.
	* For each `character_index`  in `side_characters_to_add`:
		* Find the dictionary in the API response corresponding to the index and put it in the variable `side_character`.
		* Call `self.addCharacter(side_character, my_mal_id)`.
			* (`my_mal_id` is created all the way at the top of the function)


## DBPopulate.addCharacter
This function associates an either already existing or newly created character with an anime.
### Parameters
`character` (dictionary): a dictionary which represents a character. Other functions which use `DBPopulate.addCharacter` automatically pick out the necessary dictionary from the API.

Example of the format needed for this parameter:
```
{
	"character": {
		"mal_id": 12345,
		
		...
		
		"name": "Whalen, Michael"
	}
	"role": "Main",
	"favorites": 67890,
	
	...	

}
```

`anime_mal_id` (integer): the MyAnimeList ID of the anime which you want to add the above character to.

### What it does

* Get the name and MyAnimeList ID of the character.
* Find the anime corresponding to `anime_mal_id`.
* Check if we have a `Character` in our database with the MyAnimeList ID referenced 2 steps above this.
	* If yes, associate the character to the anime.
	
	* If no, create a new `Character` with the following attributes from the `character` parameter:
		* `mal_id`
		* `character_name`
		* `role` (`Main` or `Supporting`)
		* `image_url`
	* Then associate it with the anime.

## Please note that there are various `time.sleep(1)`'s sprinkled around the functions. Please do not delete them - [the Jikan API only allows 60 requests per minute](https://docs.api.jikan.moe/#section/Information/Rate-Limiting "Jikan REST API v4 Docs").

# Please do not change existing functions inside of the `DBPopulate` class; please make a new function. 