### Let's list feature candidates here. Anything that comes to mind for now, later we can select the best ones.

- Traffic signs
  - What laws apply to a given map point? Is there a pedestrian crossing/traffic light/etc near the spot? If so, give these spots a high risk.
- Services nearby
  - Maybe the spot is a busy place, and surveillance level is higher? We might need separate features for different types of services within a certain distance from the spot. Maybe more?
- Time of day
  - Many paid parking spots are free at night. Also the level of surveillance can vary at different times of day.
- Duration of parking
  - Many parking spots are free for a certain amount of time, after which it becomes illegal or paid
- Distance from service cluster centroid
  - Obtain service data, cluster it, find "busy areas"