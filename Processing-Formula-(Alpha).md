The processing formula is currently in [`backend/processing-formula`](https://github.com/gcivil-nyu-org/spring2020-cs-gy-9223-class/tree/backend/formula-processing) branch.

Here is an excerpt of the things we used in the demo on April 1.

Unit Tests for this app is still undergoing. There might be some errors when you run on your computer.

### demo script in Django Shell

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