The implentation to access your Nightscout server is located in the "NS-API" module. To use the api you have to create an instance of the `NSApi.java` class which will take the host, port and api-secret of your NS server.

### Example
The following example will connect to a Nightscout server locatet on your local machine listening to port 1234 with the API-Secret "foobar" and will get the current server status and print it to STDOUT.

    public static void main(String[] args) {
        NSApi api = new NSApi("localhost", "1234", "foobar");
        try {
            System.out.println(api.getStatus());
        } catch (UnirestException e) {
            e.printStackTrace();
        }
    }

### Available methods
WIP
