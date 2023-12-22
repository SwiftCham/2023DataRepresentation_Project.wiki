this page allows a user to add a music review or movie review as shown below:

<img width="937" alt="Screenshot 2023-12-21 at 21 08 05" src="https://github.com/SwiftCham/2023DataRepresentation_Project/assets/117607406/8b90233b-059e-46db-adb7-d32c85c094ba">
<img width="936" alt="Screenshot 2023-12-21 at 21 07 48" src="https://github.com/SwiftCham/2023DataRepresentation_Project/assets/117607406/e94d9536-35fd-49f6-8b79-8230d5bd90d4">


as seen, the user is allowed to select which review format they will add to the database through a dropdown menu, either option then allows the user to enter parametres for their chosen review, which upon the submit button being pressed, is then processed into json data through calls in the host api service as follows:

**_add_review.js_**
```js
    axios.post('http://localhost:4000/api/addMusicReview', musicReview)
                    .then((res) => {
                        console.log(res.data);
                        navigate("/view-music-reviews"); //navigates to view music reviews page
                    }).catch((error) => {
                        console.error('Error posting music review:', error);
                    });
            }
```

**_/backend/host.js_**
```js

app.post('/api/addMusicReview', async (req, res) => {
    try {
        const newMusicReview = new MusicReviewModel(req.body); //create new music review
        const savedReview = await newMusicReview.save(); //save music review
        res.status(201).send(savedReview); //send saved review to front end review page
    } catch (err) {
        console.error("Error adding music review:", err);
        res.status(500).send("Error adding music review");
    }
});

```

these reviews are converted into data using a schema as follows:

**_/backend/host.js_**
```js

const musicReviewSchema = new mongoose.Schema({
    title: String,
    artist: String,
    genre: String,
    rating: Number,
    review: String,
    albumCover: String,
    soundcloud: String
});

```

this is then sent up to one of two collections in a mongodb database to be stored and pulled from for [viewing reviews](https://github.com/SwiftCham/2023DataRepresentation_Project/wiki/View-music-movie-reviews-page).