# Sample State
```js 
{
  entities: {
    questions: {
        1: {
            id: 1,
            authorId: 1,
            title: "What is Stack Overload?",
            body: "What is this site and why am I here?",
        }
        16: {
            id: 16,
            authorId: 24,
            title: "How do asynchronous functions behave in Javascript?",
            body: "Can anyone please explain how asynchronous functions work?",
        }
    },
    answers: {
      1: {
        id: 1,      
        authorId: 4,
        questionId: 1,
        body: "Stack Overload is a question and answer website where users can ask and answer questions pertaining to computer science and programming."   
      },
      12: {
        id: 12,      
        authorId: 17,
        questionId: 16,
        body: "Asynchronous functions are executed in a separate order from the rest of the code through an event loop",     
      }
    },
    users: {
      1: {
        id: 1,
        email: "icode@gmail.com",
        displayName: "firstuser"
        reputation: 22                 
      },
      4: {
        id: 4,
        email: "brianwin94@gmail.com",
        displayName: "Brian",
        reputation: 100                     
      },
      17: {
        id: 17,
        email: "l337lyfe@aim.com,
        displayName: "The CS Wiz",
        reputation: 233        
      },
      24: {
        id: 24,
        email: "johnjjschmidt@yahoo.com",
        displayName: "jingleheimer",
        reputation: 71                     
      }
    },
    comments: {
      1: {
        id: 1,
        commenterId: 17,
        questionId: 1,
        body: "This site is a very useful resource for all coders.",
      },
      13: {
        id: 13,
        commenterId: 24,
        answerId: 12,
        body: "That makes sense, thanks!",
      }
    },
    votes: {
      2: {
        id: 2,
        voterId: 4,
        questionId: 1,
        voteType: "up"
      },
      8: {
        id: 8,
        voterId: 24,
        questionId: "1",
        voteType: "down",
      }
      9: {
        id: ,
        voterId: 24,
        answerId: "12",
        voteType: "up"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    question: ["Question title cannot be empty", "Question body cannot be empty"]
  },
  session: { currentUserId: 4 }
}
```