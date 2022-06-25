Store Shape - Framed
```
store = {
    session: {},
    userAlbums: {
        albumId: {
            albumData,
            images: {
                imageId: {
                    imageData,
                    user: {userData of whoever uploaded image}
                }
            },
            optionalOrderedList: []
        },
    singleImage: { 
            user: {userData of whoever uploaded image},
            title: {title of image},
            description: {description of image}
            comments: {
                normalizedComments,
                user: {user who left review}
            },
            optionalOrderedList: []
        },
    allImages: { normalized images for the roll on the splash page
                 and all images for a specific album (belonging to a user }
}
```