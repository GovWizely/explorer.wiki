[This is just a rough overview. I plan to fill this out in more detail.]

1. `ember generate http-mock [PATH OF API ENDPOINT]`
2. Fill in the generated API stub with response data in the same format that the actual webservices API returns.
3. Write search/filtering logic.
4. Create your integration test.
5. Run ember server with the "test" environment: `ember server --environment=test`