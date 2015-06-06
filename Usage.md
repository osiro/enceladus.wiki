## Connecting Enceladus to TMDb.

You can easily connect Enceladus by running:

```ruby
Enceladus.connect("YOUR TMDB API KEY", { include_image_language: "pt", language: "en,null", include_adult: true })
```

If you don't have a Api Key yet, [sign up](https://www.themoviedb.org/account/signup) to TMDb and request one.

This command authenticate you api key and fetch your account configurations, such as image paths, backdrops and etc.

Here are just some usage examples, but check out [the full documentation](http://www.rubydoc.info/github/osiro/enceladus/master/frames) if you want to know how to use other features.

## Finding movies

You can find movies by TMDb ID or IMDb ID this way:

```ruby
Enceladus::Movie.find(550)
# or...
Enceladus::Movie.find("tt0137523")
```

Eventually collections of resources are paginated by TMDb API, you can navigate through the pages of resources using commands like:

```ruby
collection = Enceladus::Movie.find_by_title("Iron")
puts collection.total_pages
=> 20
puts collection.total_results
=> 1234
puts collection.current_page
=> 1

collection.all
=> [Movie, Movie, Movie, ..., Movie]

collection.next_page # fetches resources from the next page and cache them.
=> [Movie, Movie, Movie, ..., Movie]
puts collection.current_page
=> 2

collection.previous_page # retrieves the cached resources or fetch from the previous page.
=> [Movie, Movie, Movie, ..., Movie]
puts collection.current_page
=> 1

collection.current_page = 19
=> [Movie, Movie, Movie, ..., Movie]
puts collection.current_page
=> 1

collection.first # returns the first movie of the current page
=> Movie

collection.last # returns the last movie of the current page
=> Movie
```

Some other features are also available:

```ruby
Enceladus::Movie.upcoming
```

```ruby
Enceladus::Movie.now_playing
```

```ruby
Enceladus::Movie.popular
```

```ruby
Enceladus::Movie.top_rated
```

```ruby
movie = Enceladus::Movie.find(350)
movie.similar
```

```ruby
movie = Enceladus::Movie.find_by_title("Top Gun").first
movie.reload # Fetches more information about the movie profile
```

```ruby
movie = Enceladus::Movie.find("tt0137523")
movie.cast # Returns a list of cast for the movie
=> [Enceladus::Cast, Enceladus::Cast, ..., Enceladus::Cast]
movie.genres
=> [Enceladus::Genre, Enceladus::Genre, ...]

# The same for...
movie.spoken_languagues
movie.production_countries
movie.production_companies

# Also...
movie.youtube_trailers
=> [<Enceladus::YouTubeTrailer @name="Trailer 1", @size="HD", @source="SUXWAEX2jlg", @type="Trailer">]

movie.youtube_trailers.first.link
=> <URI::HTTPS:0x007fe05c9563e0 URL:https://www.youtube.com/watch?v=SUXWAEX2jlg>
```

## Using Accounts
Enceladus also supports TMDb Accounts, you can use the accounts to rate and retrieve information about rated, favourited and watchlisted movies.

```ruby
movie = Enceladus::Movie.find(550)

guest_account = Enceladus::GuestAccount.new
movie.rate!(guest_account, 7.5) # Rating a movie with a guest account

# Considering you've got an account already created in TMDb...
account = Enceladus::Account.new("your_username", "your_password")
movie.rate!(account, 8.3)
```

Having an account allows you to...

Manage your watchlist:

```ruby
account.add_to_watchlist!(23444)
account.remove_from_watchlist!(23444)

account.watchlist
=> [Movie, Movie, ..., Movie]
```

Manage favourite movies:

```ruby
account.favorite_movie!(23444)
account.unfavorite_movie!(23444)

account.favorite_movies
=> [Movie, Movie, ..., Movie]
```

Retrieve movies you rated:

```ruby
account.rated_movies
=> [Movie, Movie, ..., Movie]
```

## Production Companies

You can search for companies by running:

```ruby
marvel = Enceladus::ProductionCompany.find_by_name("Marvel").first

# And also fetch for company's movies.

marvel.movies
=> [Movie(@title="Thor"), Movie(@title="Captain America"), Movie(@title="Iron Man")]
```
## Exceptions
Well, nothing is perfect... in case something goes wrong, Enceladus will raise ```Enceladus::Exception::Api``` or ```Enceladus::Exception::ArgumentError```.

Both inherits from ```Enceladus::Exception::Base```.