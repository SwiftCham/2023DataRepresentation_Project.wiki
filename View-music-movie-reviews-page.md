These two component pages fetch data from the two collections on the mongoDB database and display them using embedding and css. there is also edit and delete functionality in the buttons to allow the users to change a review, or delete it from the database entirely.

to start the user will be greeted with a page of all the reviews of a given type, in this example we will use music reviews:
<img width="934" alt="Screenshot 2023-12-21 at 22 10 21" src="https://github.com/SwiftCham/2023DataRepresentation_Project/assets/117607406/4abea23e-a8b3-4f75-8314-6161489ef100">

as you can see each review is formatted in a neat order and auto-embeds the given soundcloud link, this embed is handled by the **iframe** condition as shown below:

**_view-music-reviews.js_**
```js
return (
        <div>
            <h1>Music Reviews</h1>
            <div className="row">
                {musicReviews.map((review) => (
                    <div className="col-sm-4" key={review._id}>
                        {/* Displays track in the format img, title,  artist, genre, review, rating and a soundcloud sample */}
                        <Card className="h-100">
                            <Card.Img variant="top" src={review.albumCover} alt="Album Cover" />
                            <Card.Body>
                                <Card.Title>{review.title}</Card.Title>
                                <Card.Subtitle className="mb-2 text-muted">{review.artist}</Card.Subtitle>
                                <Card.Subtitle className="mb-2 text-muted">{review.genre}</Card.Subtitle>
                                <Card.Text>
                                    {review.review}
                                    <br />
                                    <strong>Rating:</strong> {review.rating}
                                </Card.Text>
                                {/* Calls the soundcloud player to be embedded in the with URL parametres to customise behaviours */}
                                <iframe
                                    width="100%"
                                    height="166"
                                    frameborder="no"
                                    allow="autoplay"
                                    src={`https://w.soundcloud.com/player/?url=${review.soundcloud}&color=%23ff5500&auto_play=false&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true`}>
                                </iframe>
                                <button className='edit-button' onClick={() => navigate(`/edit-review/music/${review._id}`)}>Edit</button>
                                <button className='delete-button' onClick={() => navigate(`/delete-review/music/${review._id}`)}>Delete</button>
                            </Card.Body>
                        </Card>
                    </div>
                ))}
            </div>
        </div>
    );

```

these reviews are sent to the host api using the following function:
**_view-music-reviews.js_**
```js
const [musicReviews, setMusicReviews] = useState([]); //state for music reviews
    useEffect(() => {
        axios.get('http://localhost:4000/api/getMusicReviews')
            .then((res) => {
                setMusicReviews(res.data); //set music reviews to data 
            }).catch((error) => {
                console.error('Error fetching data:', error);
            });
    }, []);
```

the function called in the host api is this get function which gets all the review data for the specifed review type from the database:
**_/backend/host.js_**
```js
app.get('/api/getMovieReviews', async (req, res) => {
    try {
        const movieReviews = await MovieReviewModel.find(); //find all movie reviews
        res.send(movieReviews); //send movie reviews to front end
    } catch (err) {
        console.log(err);
    }
});

```

as you can see the file also has two buttons which use the ```useNavigate``` functionality these buttons are for the deletion and editing of individuel reviews, and route to deletion and editing component pages which will be covered in a seperate wiki page
[delete and edit review documentation](https://github.com/SwiftCham/2023DataRepresentation_Project/wiki/Delete-and-edit-reviews)