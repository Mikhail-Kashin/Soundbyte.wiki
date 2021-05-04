![Schema part 5](https://user-images.githubusercontent.com/75585372/117042112-90135980-acd9-11eb-86ce-6a5f85bf32f5.PNG)

***


# Main Feature Tables

## `User`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
userName | string | not null, unique
email | string | not null, unique
hashedPassword | string | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null

## `Song`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
userId | int | foreign key
albumId | int |  foreign key 
songUrl | string | not null
SongName| string | not Null
songGenre | string | 
createdAt | timestamp | not null
updatedAt | timestamp| not null

* `userId` references `User` table
* `albumID` references `Album` table

## `Album`
Column Name | Data Type | Details
------|-------|---------------------
id | int | primary key, not null
artistId | int | foreign key
albumPic | string | not null
albumName | string | not null
albumDescription | text | 
createdAt | timestamp| not null
updatedAt | timestamp| not null 

* `artistId` references `Artist` table


## `Artist`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
artistPic | string | not null
artistName | string | not null
artistBio | text |
createdAt | timestamp| not null
updatedAt | timestamp| not null 
