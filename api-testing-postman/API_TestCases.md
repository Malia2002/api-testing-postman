# API Test Cases - JSONPlaceholder

| Test Case        | Method | Endpoint        | Expected Result |
|------------------|--------|----------------|-----------------|
| Get All Posts    | GET    | /posts         | 200 OK, returns list of posts |
| Get Post by ID   | GET    | /posts/1       | 200 OK, returns post with id=1 |
| Create Post      | POST   | /posts         | 201 Created, returns new post |
| Update Post      | PUT    | /posts/1       | 200 OK, returns updated post |
| Delete Post      | DELETE | /posts/1       | 200 OK, post deleted |
