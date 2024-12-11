# Roadmap

Welcome to the AIEditor wiki! This is the place to collect and share ideas for the future of the project. Feel free to add your ideas here or open Pull requests for more features.


## Todos
- [ ] Fix token expired in Auth.py, emit request to renew token
- [ ] Fix Autocompletion to work more than once
- [ ] Add structure interaction 
- [ ] Add Rag upload and processing
- [ ] Fix formatting of chat responses 


## More Distant Ideas
- [ ] Autocompletion only lowercase comparison with user typing 
- [ ] Add pause character amount after rejecting an autocompletion, I. E. Type x characters before loading the next set of suggestion
- [ ] Improve the top menu bar
- [ ] Improve autocompletion prompt to include ... at the start end the end of the context would continue. Also, avoid cursor position and instead add token to signal cursor position. 
- [ ] For chat interaction, maybe two stage interaction. First use rag and text to ask the model what to do, be specific and then in a second step do the things and use a functional api with the functions add_text(text, position, heading, style, color), where heading is an int indicating heading level, style can be bold, italic,... and color is self explanatory, remove_text(position, length), change_heading(position, length) and change_style/color(position, length, style/color). 
- [ ] Add file overview and file selection, allow for new file creation
- [ ] Add two more columns to document. One for users with read rights and one for user with edit rights. 
- [ ] Batch database writes and find a way to synchronize a document after the connection is lost 
- [ ] Improve look of upload fields, hide the button and the link, make the divs collapsible and collapse the structure div if file was uploaded

## Ideas
- [ ] Interact with other users using rooms to broadcast changes 
- [ ] Find a way to display a cursor of an external user that collaborates on the same document