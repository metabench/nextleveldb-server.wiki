Welcome to the nextleveldb-server wiki!

Near term roadmap / tasks

Continue to improve syncing speed. Rather than making individual requests for the individual ranges in a sync operation, we will use get_records_in_ranges. Need to have a unified API for calling this on both the client and server.