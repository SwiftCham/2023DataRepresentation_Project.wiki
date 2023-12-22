The search bar is added functionality to this project, allowing users to search for any letters, keywords, or titles to a review, and returning all reviews, movie or music, that match have the letter or string combo in thier title.

this can be seen as follows when I type in "tro" so the only reviews with that strin g combo are for the Tron-based reviews:
<img width="934" alt="Screenshot 2023-12-22 at 02 53 47" src="https://github.com/SwiftCham/2023DataRepresentation_Project/assets/117607406/83c9ec5d-36bd-4480-b403-c43539da897a">

this is done by making a seperate navbar component and then using a search results componenent to display this info on a new page, the display method is almost identical to the view-reviews logic:
**_/search-results.js_**
```js
    useEffect(() => {
        const fetchResults = () => {
            axios.get(`http://localhost:4000/api/searchReviews?q=${encodeURIComponent(searchQuery)}`) //api endpoint for search
                .then((res) => {
                    setResults(res.data);
                })
                .catch((error) => {
                    console.error('Error fetching search results:', error);
                });
        };
```


and the api function simply returns all reviews with the matching identifier in title:
_**/backend/host.js**_
```js
app.get('/api/searchReviews', async (req, res) => {
    const query = req.query.q; // Get the query from the URL parameters
    try {
        // Search both movie and music reviews for the query
        const movieResults = await MovieReviewModel.find({ title: new RegExp(query, 'i') });
        const musicResults = await MusicReviewModel.find({ title: new RegExp(query, 'i') });

        res.send({ movies: movieResults, music: musicResults }); // Send the results back to the client
    } catch (err) {
        console.error("Error searching reviews:", err);
        res.status(500).send("Error searching reviews");
    }
});

```

this functionality helps to alleivate the stress of finding a review once the database has become saturated, instead of just looking in the reviews tab, all from the convenience of the navbar.