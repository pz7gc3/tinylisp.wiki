Welcome to the tinylisp wiki!

The tinylisp is a primarily a learning project. The idea is that I sometimes ant more expressive power when entering search criterias in the apps I build. I have, among other things a tine app to serach for columns in a relational DB. Sometimes I also what to restrict the search based on the datatype. Lets say that I search for 'ID' then I get all columns that has the word 'ID' in it. However if I also want to restrict the search based on datatype I enter 'ID (type int)'. I've used the tinylisp library to parse that kind of input.

I've also tried out to build the library using TDD/BDD practices. I worked out really nice. I You are familiar with _Node.js_ I'm sure You can figure it out. Assuming You have node installed this should get You going.

    npm install
    npm test