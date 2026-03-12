
scenario : Given a hotel already exists in the system
          When the administrator updates the hotel description or contact information
          Then the system should save the updated hotel information
