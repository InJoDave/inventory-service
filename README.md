# inventory-service

### DATABASE
* Service name : Inventory Service 
* Port: 8082 
* Database: inventory_db 
* Purpose: Stock management 

### Verify Inventory Database Tables

![img.png](img.png)
### Sample Data in Inventory Table
![img_1.png](img_1.png)

### Health Check Endpoints

curl http://localhost:8082/actuator/health

### Docker Logs

docker-compose logs --tail=20 inventory-service