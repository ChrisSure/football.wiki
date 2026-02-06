### Sources:
**Id**: number | unique  
**Title**: string (255)  
**Key**: string (255)  
**Link**: string (512)  
**Created**: datetime | current_timestamp()  
**Status**: enum('Active', 'Stopped', 'New')

### Articles:
**Id**: number | unique  
**Title**: string (1024)  
**Source**: string (255)  
**Image**: string (512)  
**Created**: datetime | current_timestamp()  
**Status**: enum('Published', 'New')

***

### SQL Query
CREATE TABLE sources (
    Id INT NOT NULL AUTO_INCREMENT,  
    Title VARCHAR(255) NOT NULL,
    Key VARCHAR(255);
    Link VARCHAR(512) NOT NULL,  
    Status ENUM('Active', 'Stopped', 'New') NOT NULL DEFAULT 'New',  
    Created DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,  
    PRIMARY KEY (Id)  
);

CREATE TABLE articles (
    Id INT NOT NULL AUTO_INCREMENT,  
    Title VARCHAR(1024) NOT NULL,  
    Source VARCHAR(255),  
    Image VARCHAR(512),  
    Created DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,  
    Status ENUM('Published', 'New') NOT NULL DEFAULT 'New',  
    PRIMARY KEY (Id)  
);

***

### Connection:
PORT=3000
DB_HOST=51.89.14.91
DB_PORT=3306
DB_USER=teddy
DB_PASSWORD=Messi911
DB_NAME=football