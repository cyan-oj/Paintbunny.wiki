# Backend Routes
## HTML
- ```GET /``` - ```StaticPagesController#root```
## API Endpoints
```users```
   - ```GET /api/users/``` - returns user information for drawings ancomments
   - ```GET /api/users/``` - returns user's gallery page
   - ```POST /api/users``` - sign up
```session```
   - ```POST /api/session``` - log in
   - ```DELETE /api/session``` - log out

```drawings```
   - ```GET /api/drawings``` - returns drawings filtered by tag/title
   - ```GET /api/drawings/:id``` - returns a specific drawing
   - ```POST /api/drawings``` - create a drawing
   - ```PATCH /api/drawings/:id``` - edit a drawing
   - ```DELETE /api/drawings/:id``` - delete a drawing

```comments```
   - ```GET /api/comment``` - return comments based on which drawing is being viewed
   - ```POST /api/comment``` - create comment
   - ```PATCH /api/comment/:id``` - update comment
   - ```DELETE /api/comment/:id``` - delete comment

```favorites```
- ```POST /api/favorites``` - favorite a drawing
- ```DELETE /api/favorites/:id``` - unfavorite a drawing