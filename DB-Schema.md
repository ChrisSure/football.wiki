### Sources:
**Id**: number | unique  
**Title**: string (255)  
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