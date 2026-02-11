sequenceDiagram
    participant browser
    participant server

    Note right of browser: User writes a note and clicks Save

    browser->>browser: JavaScript handles submit event
    browser->>browser: preventDefault()

    browser->>server: POST
    activate server
    Note right of server: Server saves new note
    server-->>browser: 201 Created (JSON response)
    deactivate server

    Note right of browser: JavaScript updates notes list in UI
