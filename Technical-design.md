## System Architecture

- **Use Case Diagram:**  
  Provides an overview of user interactions with the system. It includes key activities such as managing profiles, completing challenges, purchasing items from the shop, and interacting with the garden and leaderboard.

![image](https://github.com/user-attachments/assets/17a909b4-6b47-4178-bfcd-033d4efb56a9)


- **Architectural Diagram:**  
  Depicts the system's architecture, highlighting the main microservices:  
  - **Challenges Microservice:** Handles daily challenges, including creation, retrieval, and completion tracking. Integrates with the UserProfileComponent for rewards and CO2 savings.  
  - **Shop Microservice:** Manages shop inventory, item purchases, and updates to the user's garden. Connects with the CoinsComponent to handle transactions.  
  - **User Microservice:** Oversees user authentication, profile management, and data retrieval, such as completed challenges, coins, and CO2 stats. 

 
![image1](https://github.com/user-attachments/assets/2802a73b-dbaf-47bf-8238-4a8b70991884)

