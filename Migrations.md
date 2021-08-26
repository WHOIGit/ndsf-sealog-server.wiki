Sealog does not yet have database migrations, and this has caused some grief when older versions of the database are not compatible.

Here are some notes from migrating from Sealog Alvin 0.9.0 to 1.0.12-rc.

Cruises need a `cruise_vessel` specified, which is always the R/V *Atlantis*.

    db.cruises.updateMany(
        { $or: [
          { "cruise_additional_meta.cruise_vessel": { $exists: false } },
          { "cruise_additional_meta.cruise_vessel": "" },
        ] },
        { $set: { "cruise_additional_meta.cruise_vessel" : "R/V Atlantis" } }
    )

To reset the admin user password, compute the password:

    python3 -c 'import bcrypt; print(bcrypt.hashpw(b"asdf", bcrypt.gensalt(10)))' 

and insert it into the database with: 

    db.users.update({ username: "admin" }, { $set: { password: "<output of above command>" } })

---

On April 28, 2021 the cruise SKQ201918S had an error in which the `cruise_pi` key was in the cruise structure rather than under `cruise_additional_meta`.

    db.cruises.update(
        { "cruise_pi": { $exists: true } },
        { $rename: { "cruise_pi" : "cruise_additional_meta.cruise_pi" } }
    )

---

On upgrade to Sealog version 2.1.3 we saw database errors from `cruise_additional_meta.cruise_name` being empty, perhaps due to this change 91a63c3062746da5f4f100027583e2e706232fc9 probably because `cruiseSuccessResponse` includes a `cruiseAdditionalMetaCreate` mapping. 

    db.cruises.updateMany(
        { $or: [
          { "cruise_additional_meta.cruise_name": { $exists: false } },
          { "cruise_additional_meta.cruise_name": "" },
        ] },
        { $set: { "cruise_additional_meta.cruise_name" : "Untitled Cruise" } }
    )

---

We had a request to show "Local X/Y/Z" instead of "Alvin X/Y/Z" especially with Jason.

    for (var d of ["x","y","z"]) {
        db.event_aux_data.updateMany(
            { "data_array.data_name": "alvin_" + d },
            { $set: { "data_array.$.data_name" : "local_" + d } }
        )
    }

    db.event_aux_data.updateMany(
        { "data_source": "vehicleRealtimeAlvinCoordData" },
        { $set: { "data_source" : "vehicleRealtimeLocalCoordData" } }
    )

