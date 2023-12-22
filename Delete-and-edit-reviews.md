these two componenents are seperate js files which which call to the host js to rather edit an existing database entry or to delete the entry entirely.
To start, here is the edit js page:
<img width="934" alt="Screenshot 2023-12-21 at 23 19 15" src="https://github.com/SwiftCham/2023DataRepresentation_Project/assets/117607406/8ffddcd9-4614-4a97-80d9-9ae34820ea8c">

In this example we are editing a music review. Double tapping on the dropdown will allow us to pull previously entered information as an example. as you can see the url takes in the current music review id and sends this url to host.js to post information. when submit is pressed the new edited review is written over the old one while taking the same internal mongo id space.

the logic for editing the review is handled in a seperate html form and is sent to host.js with the following block, note the in-line if-statement which will dictate the function called from the api:
_**/edit-review.js**_
```js
const handleSubmit = (e) => {
        e.preventDefault();
        const apiEndpoint = type === 'movie' ? `http://localhost:4000/api/updateMovieReview/${id}` : `http://localhost:4000/api/updateMusicReview/${id}`;
        axios.put(apiEndpoint, review)
            .then(() => {
                navigate(`/${type}Reviews`); // Navigate back to the list of reviews after updating
            })
            .catch(err => console.error(err));
    };
```

the function called in the api uses the ```put``` method, alongside the ```findByIdAndUpdate``` to update the values within a given review id, with error catching if any issues arise, the logic is as follows:
**_/backend/host.js_**
```js
app.put('/api/updateMusicReview/:id', async (req, res) => {
    try {
        const updatedReview = await MusicReviewModel.findByIdAndUpdate(
            req.params.id, //Get the ID from the URL parameters
            req.body, 
            { new: true } //Return the updated document
        );
        if (!updatedReview) {
            return res.status(404).send('No review with that ID found.'); //if no review found, send error
        }
        res.send(updatedReview); //send updated review to front end
    } catch (err) {
        console.error("Error updating music review:", err);
        res.status(500).send("Error updating music review");
    }
});

```


Secondly the delete functionality, simply takes the user to a seperate page with a button. to confirm the deletion of the selected review, once again. the url is used to gauge review id.
The function called to communicate the delete to the api is shown as follows:
_**/delete-review.js**_
```js
    const handleDelete = async () => {
        const apiEndpoint = type === 'movie' ? `http://localhost:4000/api/deleteMovieReview/${id}` : `http://localhost:4000/api/deleteMusicReview/${id}`;
        try {
            await axios.delete(apiEndpoint); // Make the DELETE request
            navigate(`/view-${type}-reviews`); // Navigate back to the list of reviews after deleting
        } catch (err) {
            console.error(err);
        }
    };
```

and the logic in the api to handle the delete to the database using the ```delete``` and  ```findByIdAndDelete``` handlers is as follows:
_**/backend/host.js**_
```js
app.delete('/api/deleteMusicReview/:id', async (req, res) => {
    try {
        const deletedReview = await MusicReviewModel.findByIdAndDelete( //find and delete music review based on ID
            req.params.id, // Get the ID from the URL parameters
            req.body, // Use the body of the request for the update
            { new: true } // Return the updated document
        );
        if (!deletedReview) {
            return res.status(404).send('No review with that ID found.'); //if no review found, send error
        }
        res.send(deletedReview); //send deleted review to front end
    } catch (err) {
        console.error("Error deleting music review:", err);
        res.status(500).send("Error deleting music review");
    }
});
```

this data gets fully deleted from the database and the user is taken back to the view reviews page when either edit or delete is finished.

