Scenario :Given a hotel exists and is active
          When the administrator deactivates the hotel
          Then the hotel should become unavailable for new reservations
           And existing reservations should remain valid
