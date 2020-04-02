The processing formula is currently in [`backend/processing-formula`](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/tree/backend/formula-processing) branch.

Unit Tests for this app is still undergoing. There might be some errors when you run on your computer.

The new structure of the app:

`ag_data/`

- `formulas/`: everything related to formula processing
    - `ingestion_engine.py`: the IngestionEngine class to receive and process incoming sensor measurements
    - `system/`: built-in collections of sensor formulas that ship with the product
        - `mercury_formulas.py`: the first collection of sensor formulas
    - `user/`: user's formula collections
        - `alice_formulas.py`: a collection of user's collection entitled Alice
        - `bob_formulas.py`: a collection of user's collection entitled Alice
- `presets/`: functions and presets that provide built-in presets, and helper functions for managing sample data.
    - `built_in_sensor_types.py`
    - `helpers.py`
    - `sample_user_data.py`
- `utilities.py`: functions that help with usage of data model, that will be used by other modules
- `...`


### demo script in Django Shell
Here is an excerpt of the things we used in the demo on April 1.

create built-in sensor types in the database

    from ag_data import utilities
    utilities.createOrResetAllBuiltInSensorTypes()

create a sensor to generate simulated measurements

    from ag_data.presets import helpers
    sensor = helpers.createSensorFromPresets(2)

create a venue and event to associate this simulation session

    venue = helpers.createVenueFromPresets(0)
    event = helpers.createEventFromPresets(venue, 0)

create a simulator to start a session

    from ag_data.simulator import Simulator
    sim = Simulator()
    sim.setUp(venue, event, sensor)

use current timestamp to log a single measurement

    from django.utils import timezone
    sim.logSingleMeasurement(timezone.now())

continuously generate measurements, at 1Hz

    sim.logLiveMeasurements(1)