### Sources:
**id**: number | unique  
**title**: string (255)  
**key**: string (255)  
**link**: string (512)  
**created**: datetime | current_timestamp()  
**status**: enum('Active', 'Stopped', 'New')

### Articles:
**id**: number | unique  
**title**: string (1024)  
**source**: string (255)  
**image**: string (512)  
**created**: datetime | current_timestamp()  
**status**: enum('Published', 'New')

***

### SQL Query
CREATE TABLE `sources` (  
  `Id` INT(11) NOT NULL AUTO_INCREMENT,  
  `Title` VARCHAR(255) NOT NULL,  
  `Link` VARCHAR(512) NOT NULL,  
  `Status` ENUM('Active', 'Stopped', 'New') NOT NULL DEFAULT 'New',  
  `Created` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,  
  `key` VARCHAR(255) NULL DEFAULT NULL,  
  PRIMARY KEY (`Id`),  
  UNIQUE KEY `uniq_sources_key` (`key`)  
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