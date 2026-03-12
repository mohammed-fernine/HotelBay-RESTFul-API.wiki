Scenario: Given a hotel exists in the system
          When a user requests the hotel details
          Then the system should return the hotel name, description, location, and services
