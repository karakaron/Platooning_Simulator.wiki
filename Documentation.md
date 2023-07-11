<!-- markdownlint-disable -->

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Core`






---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L8"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Simulation`
Top level simulation class that handles the connection to Carla and executes steps of the simulation. 

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L10"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(
    host='localhost',
    port=2000,
    world='Town06',
    large_map=True,
    render=True,
    synchronous=True,
    dt=0.01,
    active_distance=2000
)
```

Initialise. 



**Args:**
 
 - <b>`host`</b>:  Carla server host 
 - <b>`port`</b>:  Carla server port 
 - <b>`world`</b>:  The chosen Carla world 
 - <b>`large_map`</b>:  True if using a large map, False otherwise 
 - <b>`render`</b>:  Turns rendering on (True) or off (False) 
 - <b>`synchronous`</b>:  Turns synchronous mode on (True) or off (False). Synchronous mode is highly recommended 
 - <b>`dt`</b>:  length of a simulation time step 
 - <b>`active_distance`</b>:  the distance (from "hero" vehicles) within which vehicles are simulated when using a large map. All vehicles are marked as "hero" here by default. 




---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L48"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `add_platoon`

```python
add_platoon(platoon)
```

Add a new platoon. 

A Platoon object automatically calls this on initialisation. 



**Args:**
 
 - <b>`platoon`</b>:  the Platoon instance to be added 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L89"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `get_vehicle_blueprints`

```python
get_vehicle_blueprints()
```

Get available vehicle blueprints from Carla. 



**Returns:**
  Return all available Carla vehicle blueprints. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L98"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `release_synchronous`

```python
release_synchronous()
```

Turn off synchronous mode to avoid blocking the simulation server. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L71"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `run`

```python
run(steps, step_callback, control_steps_per_sampling=10)
```

Run an entire simulation. 

Alternatively, a loop can be used that directly calls run_step in each iteration. 



**Args:**
 
 - <b>`steps`</b>:  the total number of simulation steps 
 - <b>`step_callback`</b>:  a callback function to be called in each step 
 - <b>`control_steps_per_sampling`</b>:  the number of PID iterations per new control input computation by the platooning controllers 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L59"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `run_step`

```python
run_step(mode='control')
```

Run one step of the simulation. 



**Args:**
 
 - <b>`mode`</b>:  "control" or "sample", low-level PID control is run in both cases, new control inputs are only computed if "sample" is passed 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L104"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `tick`

```python
tick()
```

Send a tick to the simulation server. 


---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L109"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Platoon`
Platoon represents a simulated vehicle platoon. It contains a lead vehicle and a number of follower vehicles. 

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L111"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(simulation)
```

Initialise. 



**Args:**
 
 - <b>`simulation`</b>:  the Simulation instance to be used. 




---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L153"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `add_follower_vehicle`

```python
add_follower_vehicle(blueprint, spawn_point, index=None)
```

Initialise a new follower vehicle. 



**Args:**
 
 - <b>`blueprint`</b>:  carla.ActorBlueprint for the new vehicle 
 - <b>`spawn_point`</b>:  carla.Transform where the new vehicle is spawned 
 - <b>`index`</b>:  vehicle index in the platoon, 0 is the lead vehicle 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L140"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `add_lead_vehicle`

```python
add_lead_vehicle(blueprint, spawn_point)
```

Initialise the platoon's lead vehicle. 



**Args:**
 
 - <b>`blueprint`</b>:  carla.ActorBlueprint for the new vehicle 
 - <b>`spawn_point`</b>:  carla.Transform where the new vehicle is spawned 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L260"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `merge`

```python
merge(other, tm_port=None)
```

Merge another Platoon into self at the end. 

Either both or neither of the lead vehicles should be on autopilot. 



**Args:**
 
 - <b>`other`</b>:  the Platoon instance to be merged into this one 
 - <b>`tm_port`</b>:  Carla Traffic Manager port if the lead vehicles are on autopilot. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L202"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `reindex`

```python
reindex()
```

Adjust the index attributes of the Vehicle instances in the platoon to match the actual order. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L186"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `run_pid_step`

```python
run_pid_step()
```

Run one step of PID control on each vehicle using their own controllers. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L207"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `split`

```python
split(first, last, tm_port=None)
```

Split the platoon into two. 

A new Platoon instance is created from the vehicles between indices first and last. If the lead vehicle is on autopilot, the new platoon's lead vehicle will be as well. 



**Args:**
 
 - <b>`first`</b>:  first vehicle of the new platoon 
 - <b>`last`</b>:  last vehicle of the new platoon 
 - <b>`tm_port`</b>:  Traffic Manager port if the lead vehicle is on autopilot, None otherwise. 



**Returns:**
 the new Platoon and the controller of its lead vehicle (if it is not on autopilot). 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L170"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `store_follower_waypoints`

```python
store_follower_waypoints()
```

Save follower vehicles' waypoints in self.lead_waypoints. 

This can be used to avoid vehicles further back cutting the corner if the lead vehicle turns right after spawning. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L179"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `take_measurements`

```python
take_measurements()
```

Take measurements and compute new reference velocities by the platooning controllers of follower vehicles. 


---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L293"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Vehicle`
Basic vehicle class. 

Vehicle represents a vehicle in the simulation. It should be initialised by the add_follower_vehicle or add_lead_vehicle method of a Platoon instances and spawns a carla vehicle with added features. If it represents the lead vehicle, it can either be controlled by autopilot or a LeadNavigator instance (or a custom method, e.g. based on LowLevelController). All attribute and method calls that do not correspond to added platooning-specific features are passed on to the underlying carla.Vehicle instance. 

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L307"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(blueprint, spawn_point, world, index)
```

Initialise. 



**Args:**
 
 - <b>`blueprint`</b>:  carla.ActorBlueprint for the new vehicle 
 - <b>`spawn_point`</b>:  carla.Transform where the new vehicle is spawned 
 - <b>`world`</b>:  carla.World in which the simulation takes place 
 - <b>`index`</b>:  vehicle index in the platoon, 0 is the lead vehicle 


---

#### <kbd>property</kbd> acceleration

Signed norm of acceleration. Warning: can be inaccurate. 

---

#### <kbd>property</kbd> autopilot

True if the vehicle is on autopilot, False otherwise. 

---

#### <kbd>property</kbd> heading

The angle in which the vehicle is headed in Carla's coordinate system. 

---

#### <kbd>property</kbd> speed

Norm of velocity in m/s. 



---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L337"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `attach_controller`

```python
attach_controller(controller)
```

Attach a controller (e.g. FollowerController, LeadNavigator). 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L389"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `control`

```python
control(lead_waypoints)
```

For a follower vehicle, this method applies one control step. 



**Args:**
 
 - <b>`lead_waypoints`</b>:  saved waypoints of the lead vehicle, this vehicle will try to follow the same spatial trajectory. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L379"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `distance_to`

```python
distance_to(other)
```

Distance to another vehicle. 



**Args:**
 
 - <b>`other`</b>:  the other vehicle. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L341"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `set_autopilot`

```python
set_autopilot(is_autopilot, tm_port)
```

Turn on Carla autopilot. 



**Args:**
 
 - <b>`is_autopilot`</b>:  True or False for turning autopilot on or off, resp. 
 - <b>`tm_port`</b>:  the Carla Traffic Manager port 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\Core.py#L398"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `transform_ahead`

```python
transform_ahead(distance, force_straight=False)
```

Return a carla.Transform ahead (or behind with a negative distance) of the vehicle. 



**Args:**
 
 - <b>`distance`</b>:  distance in meters 
 - <b>`force_straight`</b>:  if True, return a point on a straight line ahead, if false, follow the road 




---



<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `PlatooningControllers`






---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L8"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `LowLevelController`
Basic structure for low-level controllers. 

This class provides the basic structure for a low-level controller that translates reference velocity inputs into throttle / brake control while taking care of lateral control too. 

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L15"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(
    vehicle,
    pid_args_lateral=None,
    pid_args_longitudinal=None,
    max_brake=0.3,
    max_throttle=1
)
```

Initialise. 



**Args:**
 
 - <b>`vehicle`</b>:  Vehicle instance to be controlled 
 - <b>`pid_args_lateral`</b>:  lateral PID parameters (K_P, K_I, K_D, dt) as a dictionary 
 - <b>`pid_args_longitudinal`</b>:  longitudinal PID parameters (K_P, K_I, K_D, dt) as a dictionary 
 - <b>`max_brake`</b>:  max brake input (between 0 and 1) 
 - <b>`max_throttle`</b>:  max throttle input (between 0 and 1) 


---

#### <kbd>property</kbd> vehicle








---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L55"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `FollowerController`
Low-level controller for follower vehicles. 

Low-level controller for follower vehicles. Reference velocity is given by a user-defined callback function at every sampling time step. Lateral control tracks the spatial trajectory of the lead vehicle. 

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L62"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(
    vehicle,
    control_function,
    platoon,
    handbrake_on_stop=False,
    parameters=None,
    dependencies=None,
    pid_args_lateral=None,
    pid_args_longitudinal=None,
    max_brake=0.3,
    max_throttle=1
)
```

Initialise. 



**Args:**
 
 - <b>`vehicle`</b>:  Vehicle instance to be controlled 
 - <b>`control_function`</b>:  a function that returns reference velocity in each sampling time step 
 - <b>`platoon`</b>:  Platoon instance which the controlled vehicle is in 
 - <b>`handbrake_on_stop`</b>:  engages handbrake when the measured and desired speed are both close to 0 
 - <b>`parameters`</b>:  ordered list of 2-tuples of vehicle indices (in the platoon) and corresponding attributes to pass to control_function as arguments; index 0 is the current vehicle 
 - <b>`dependencies`</b>:  list of indices of Vehicle instances to pass to control_function as arguments; index 0 is the current vehicle. Either parameters or dependencies should be specified, never both. 
 - <b>`pid_args_lateral`</b>:  lateral PID parameters (K_P, K_I, K_D, dt) as a dictionary 
 - <b>`pid_args_longitudinal`</b>:  longitudinal PID parameters (K_P, K_I, K_D, dt) as a dictionary 
 - <b>`max_brake`</b>:  max brake input (between 0 and 1) 
 - <b>`max_throttle`</b>:  max throttle input (between 0 and 1) 


---

#### <kbd>property</kbd> vehicle







---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L105"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `compute_control`

```python
compute_control(lead_waypoints, index)
```

Compute one PID control step. 



**Args:**
 
 - <b>`lead_waypoints`</b>:  stored waypoints of the lead vehicle to track 
 - <b>`index`</b>:  index of the current vehicle in the platoon 



**Returns:**
 Carla.VehicleControl with the appropriate control values 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L93"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `compute_target_speed`

```python
compute_target_speed(index)
```

Compute reference velocity using the given control function (self.control_function). 



**Args:**
 
 - <b>`index`</b>:  index of the current vehicle in its platoon 


---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L137"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `LeadNavigator`
Low-level controller for the lead vehicle. 

Navigator for the lead vehicle. It follows user-defined velocities and aims to go as straight as possible. Traffic rules are ignored. 

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L143"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(
    vehicle,
    initial_speed=0,
    pid_args_lateral=None,
    pid_args_longitudinal=None,
    max_brake=0.3,
    max_throttle=1
)
```

Initialise. 



**Args:**
 
 - <b>`vehicle`</b>:  Vehicle instance to be controlled 
 - <b>`initial_speed`</b>:  initial speed of the vehicle 
 - <b>`pid_args_lateral`</b>:  lateral PID parameters (K_P, K_I, K_D, dt) as a dictionary 
 - <b>`pid_args_longitudinal`</b>:  longitudinal PID parameters (K_P, K_I, K_D, dt) as a dictionary 
 - <b>`max_brake`</b>:  max brake input (between 0 and 1) 
 - <b>`max_throttle`</b>:  max throttle input (between 0 and 1) 


---

#### <kbd>property</kbd> vehicle







---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L201"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `find_next_waypoint`

```python
find_next_waypoint()
```

Find the next waypoint to follow out of self.waypoints_ahead. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L180"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `find_waypoints_ahead`

```python
find_waypoints_ahead()
```

Find waypoints ahead in the current lane. These are then followed until the end of the lane. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L164"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `reset_waypoints`

```python
reset_waypoints()
```

Recompute all waypoints to follow in self.waypoints_ahead. 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L213"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `run_step`

```python
run_step()
```

Run one step of PID control. 



**Returns:**
  Carla.VehicleControl with control values from the PID controllers 

---

<a href="https://github.com/karakaron/Platooning_Simulator/blob/main\src\PlatooningSimulator\PlatooningControllers.py#L171"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `set_target_speed`

```python
set_target_speed(target_speed)
```

Set a new target speed. 



**Args:**
 
 - <b>`target_speed`</b>:  new target speed to attain (in km/h) 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
