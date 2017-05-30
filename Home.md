# Features

- Retrieves and displays links from database storage
- Works in all browsers
- Editable links and references
- Displays images associated with each link
- Calendar widget - displays calendar events (not editable)

# Definition of Done 

## Database Storage
- Display Links - **get_links_of_user(u_auth: character varying)**
    - By default displays all links in database associated with a particular user
    - Takes in the third party id of the user (ex: google id)
    - Orders by importance
    - If u_auth does not belong to a registered user, return error code 4
    - Needs DB
    - [Needs DB Connector](https://github.com/cjblink1/HomePage/commit/00cfe51d2337bd61a936e16451ed71a605e9edd0)
    - Needs Input Validator
- Create Link - **create_link(link_name: varchar(50),   
                              link_url: varchar(1000),  
                              u_auth: varchar(50))**
    - Link should have Name and URL
    - [Links should not be created without Name or URL](https://github.com/cjblink1/HomePage/commit/855192e9ceab2de4c27382d3d57ca0909fbd137d)
    - If one or more of the parameters are null, return error code 5.
- Update Link - **update_link(link_id: integer,  
                              link_name: varchar(50),  
                              link_url: varchar(1000),  
                              u_auth: varchar(50))**
    - Link should be updated with new parameters
    - If parameter is null, it should not be modified
- Delete Link - **delete_link(link_id: integer,  
                              u_auth: varchar(50))**
    - Link should be removed from database
- Click Link - **click_link(link_id: integer,  
u_auth: varchar(50))**
    - When link is clicked, maintains statistics about most recently visited


## API Routes

### GET /api/links/id_token/:id_token
**Parameters**:   
id_token: string

Returns all links associated with the given user.  
If id_token is invalid, send error code 1.  

### POST /api/links
**Parameters**:  
id_token: string  
link_url: string

Creates a link associated with the given user.  
Default Name should be title from OG Meta tags.    
If id_token is invalid, send error code 1.  
If link_url is invalid, send error code 2.

### PUT /api/links
**Parameters**:  
id_token: string  
link_id: number  
link_url?: string   
link_name?: string

Modifies given link associated with link_id.  
If id_token is invalid, send error code 1.  
If link_url is present and invalid, send error code 2.  
If link_id is not valid, send error code 3.

### DELETE /api/links/link_id/:link_id/id_token/:id_token
**Parameters**:  
id_token: string  
link_id: number

Deletes a link associated with the given user.  
If id_token is invalid, send error code 1.  
If link_id is invalid, send error code 3.

### POST /api/links/click/
**Parameters**:  
id_token: string  
link_id: number  

Updates link modified entry to most recently modified.  
If id_token is invalid, send error code 1.  
If link_id is invalid, send error code 3.

## Front End
- Displaying Links
    - Must display the link name
    - If no image is associated, don't display any image
    - Clicking on the link should result in:
        - A backend update to record that the link was clicked
        - Navigation away from the app to the new link
- Updating links
    - Each link should have a button that enables editing
    - The user should be able to change the name and url of each link
    - The user should be able to save changes to the link
    - When the user saves changes, the link is updated and the user is redirected to the main page

## Error Codes
1 - Invalid id_token  
2 - Invalid link url  
3 - Invalid link_id  
4 - Invalid user  
5 - Null parameter