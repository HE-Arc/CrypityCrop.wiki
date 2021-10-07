## Principe de base de l'application
![](https://i.imgur.com/7zCNA58.png)

## Base de données
- Nom : **crypitycropdb**
- tables : 
    - **Users**
        |  field name  | PK  |  type   | size | AI  | FK  | Unique | NOT NULL | Default |
        |:------------:|:---:|:-------:|:----:|:---:|:---:|:------:|:--------:|:-------:|
        |    **id**    |  X  |   int   |  5   |  X  |     |   X    |    X     |         |
        | **username** |     | varchar |  25  |     |     |   X    |    X     |         |
        | **password** |     | varchar | 255  |     |     |        |    X     |         |
        |  **email**   |     | varchar |  64  |     |     |   X    |    X     |         |
        
     - **User_vault**
        |    field name     | PK  |  type   | size | AI  | FK  | Unique | NOT NULL | Default |
        |:-----------------:|:---:|:-------:|:----:|:---:|:---:|:------:|:--------:|:-------:|
        | **user_vault_id** |  X  |   int   |  5   |  X  |     |   X    |    X     |         |
        |    **user_id**    |     |   int   |  5   |     |  X  |        |    X     |         |
        |   **vault_id**    |     |   int   |  5   |     |  X  |        |    X     |         |
        |  **vault_keys**   |     | varchar | 255  |     |     |        |    X     |         |
        
    - **Vaults**
        | field name | PK  |  type   | size | AI  | FK  | Unique | NOT NULL | Default | 
        |:----------:|:---:|:-------:|:----:|:---:|:---:|:------:|:--------:|:-------:| 
        |   **id**   |  X  |   int   |  5   |  X  |     |   X    |    X     |         | 
        |  **name**  |     | varchar |  25  |     |     |        |    X     |         | 
        
    - **Folders**
        |  field name   | PK  |  type   | size | AI  | FK  | Unique | NOT NULL | Default |
        |:-------------:|:---:|:-------:|:----:|:---:|:---:|:------:|:--------:|:-------:|
        |    **id**     |  X  |   int   |  5   |  X  |     |   X    |    X     |         |
        | **vault_id**  |     |   int   |  5   |     |  X  |        |    X     |         |
        | **folder_id** |     |   int   |  5   |     |  X  |        |          |         |
        |   **name**    |     | varchar |  25  |     |     |        |    X     |         |
        
    - **Passwords**
        |  field name   | PK  |  type   | size | AI  | FK  | Unique | NOT NULL | Default |
        |:-------------:|:---:|:-------:|:----:|:---:|:---:|:------:|:--------:|:-------:|
        |    **id**     |  X  |   int   |  6   |  X  |     |   X    |    X     |         |
        | **vault_id**  |     |   int   |  5   |     |  X  |        |    X     |         |
        | **folder_id** |     |   int   |  5   |     |  X  |        |          |         |
        |   **title**   |     | varchar | 255  |     |     |        |    X     |         |
        | **username**  |     | varchar |  64  |     |     |        |          |         |
        |   **email**   |     | varchar |  64  |     |     |        |          |         |
        | **password**  |     | varchar | 255  |     |     |        |          |         |

