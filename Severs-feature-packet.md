# Servers
## Models required:
* Server model with id, name, image, many to many rel with users, one to many rel with channels
## Endpoints required:
* "/" display all servers and potentially all friends
* "/" to create new servers
* "/<int:serverId>/edit" to update
* "/<int:serverId>/delete" to delete

## Wire frame for landing page
![landing page](https://user-images.githubusercontent.com/108553712/230512002-5f9380d4-69f7-44aa-8626-a368539ec49e.png)

## Wire frame for server
![server](https://user-images.githubusercontent.com/108553712/230512638-83dc58cf-e318-4b7f-87e4-6b4144d33a05.png)
