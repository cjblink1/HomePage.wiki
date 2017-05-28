# Features

- Retrieves and displays links from database storage
- Works in all browsers
- Editable links and references
- Displays images associated with each link
- Calendar widget - displays calendar events (not editable)

# Definition of Done 

## Database Storage
- Display Links - **get_all_links(u_auth: varchar(50))**
    - By default displays all links in database
    - Orders by importance
- Create Link - **create_link(link_name: varchar(50),   
                              link_url: varchar(1000),  
                              u_auth: varchar(50))**
    - Link should have Name and URL
    - Links should not be created without Name or URL
- Update Link - **update_link(link_id: varchar(50),  
                              link_name: varchar(50),  
                              link_url: varchar(1000),  
                              u_auth: varchar(50))**
    - Link should be updated with new parameters
    - If parameter is null, it should not be modified
- Delete Link
    - Link should be removed from database
- Click Link
    - When link is clicked, maintains statistics about most recently visited


## API Routes

### GET /api/links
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

### DELETE /api/links
**Parameters**:  
id_token: string  
link_id: string

Deletes a link associated with the given user.  
If id_token is invalid, send error code 1.  
If link_id is invalid, send error code 3.

## Front End
- Displaying Links
    - Must display the link name
    - If no image is associated, don't display any image
    - Clicking on the link should result in:
        - A backend update to record that the link was clicked
        - Navigation away from the app to the new link

## Error Codes
1 - Invalid id_token  
2 - Invalid link url  
3 - Invalid link_id  
4 - 

