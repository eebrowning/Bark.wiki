```
store = {
    session: {},
    placeDetail: {
        placeId: {
            placeData,
            user: { userData: "for place manager" },
            reviews: {
                reviewId: {
                    reviewData,
                    user: { userData: "of author" }
                },
                optionalOrderedList: []
            }
        }
    },
    allPlaces: {
        placeId: {
            placeData,
            user: { userData: "for place manager" }
        },
        optionalOrderedList: []
    }
}
```