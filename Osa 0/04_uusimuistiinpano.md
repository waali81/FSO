SequenseDiagram
    participant browser
    participant server

    Note right of browser: User writes something text into input field
    Note right of browser: User clicks Save button

    browser->>browser: JavaScript handles form submit event
    browser-->>browser: preventDefault()

    browser-->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    activate server
    Note right of server: Server saves new note
    server-->>browser: HTTP 302
    deactive server

    Note right of browser: Browser updates page