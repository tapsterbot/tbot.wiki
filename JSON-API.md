## Go to a point:
    HTTP POST <robotURL>/go

    x: millimeters (Number, float)
    y: millimeters (Number, float)

    Example Data:
    { "x": 0,
      "y": 0 }
     
    { "x": 50,
      "y": -50 }

    Command Line Example:
    curl \
      -H "Content-type: application/json" \
      -X POST \
      -d '{"x":0,"y":0}' \
      http://localhost:8080/go
    "OK"

    $ curl \
      -H "Content-type: application/json" \
      -X POST \
      -d '{"x":50,"y":-50}' \
      http://localhost:8080/go
    "OK"


## Moving stylus up:
    HTTP POST <robotURL>/up

    Command Line Example:
    $ curl -X POST http://localhost:8080/up
    "OK"


## Moving stylus down:
    HTTP POST <robotURL>/down

    Command Line Example:
    $ curl -X POST http://localhost:8080/down
    "OK"
