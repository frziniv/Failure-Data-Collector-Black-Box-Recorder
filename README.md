# Failure-Data-Collector-Black-Box-Recorder
# PostMortem.py

import json
from datetime import datetime

class BlackBoxRecorder:
    def __init__(self):
        self.log_file = "failure_logs.json"

    def record_failure(self, state_data: dict):
        """
        Logs the state of the agent at the moment of defeat.
        Includes timestamp and all vital metrics.
        """
        failure_entry = {
            "timestamp": datetime.now().isoformat(),
            "final_state": state_data
        }
        
        try:
            with open(self.log_file, "a") as f:
                f.write(json.dumps(failure_entry) + "\n")
            print("[BLACK-BOX] Terminal state recorded for analysis.")
        except Exception as e:
            print(f"[ERROR] Failed to log failure state: {e}")

# Example Usage
if __name__ == "__main__":
    recorder = BlackBoxRecorder()
    # Simulating a defeat state
    death_state = {
        "hp": 0,
        "stamina": 5.2,
        "nearby_enemies": 3,
        "last_action": "Sprint",
        "position": {"x": 120, "y": 45}
    }
    recorder.record_failure(death_state)
