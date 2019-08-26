Run through the steps below to get started. If you need to do anything more complex, there are some examples in the `/examples` directory of this repository. You can also [check out the full documentation on godoc.org](https://godoc.org/gopkg.in/pd93/plog.v0)

1. Import the package (aliasing to `log` is recommended)

    ```go
    import (
        log "gopkg.in/pd93/plog.v0"
    )
    ```

1. Create/open a log file

    ```go
	logFile, err := os.OpenFile("log.json", os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0644)
	if err != nil {
		return err
	}
	defer logFile.Close()
    ```

1. Set up your loggers

    ```go
    // Standard logger
	log.AddLogger("std", log.NewLogger())

    // JSON file logger
	log.AddLogger("json", log.NewJSONFileLogger(logFile))
    ```

1. Log things!

    ```go
    // Write to all loggers
    log.Info("Starting process")
    log.Debug(vars, to, debug)
    log.Debugf("%.2f", num)

    // Write to a specific logger
    log.GetLogger("std").Info("Special log that only prints to stdout")
    ```