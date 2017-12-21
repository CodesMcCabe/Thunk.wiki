```
{
  entities: {
    channels: {
      1: { // current channel
        id: 1,
        name: 'general',
        description: 'general chat',
        img_url: 'thunk logo',
        user_ids: [1, 2, 3],
        message_ids: [1, 2]
      },
      2: {
        id: 2,
        name: 'general chat 2',
      },
      3: {
        id: 3,
        name: 'general chat 3',
      }
    },
    users: {
      6: {
        id: 1,
        username: 'cody',
        img_url: 'cody_pic'
      }
      7: {
        id: 2,
        username: 'bob',
        img_url: 'bob_pic'
      },
      8: {
        id: 3,
        username: 'sally',
        img_url: 'sally_pic'
      }
    },
    
    messages: {
      4: {
        id: 4,
        body: 'asdf',
        user_id: 1,
        channel_id: 1,
        time: timestamp,
        child_message_ids: [6, 7],
      },
      5: {
        id: 5
        body: 'asdf',
        user_id: 1,
        channel_id: 1,
        time: timestamp,
        child_message_ids: []
      }
    }
  },
  
  ui: {
    dropdown: null, // or the dropdown itself
    loading: true,
    modal: true,
    currentChannel: 1,
  }
  
  errors: {
    session: ['Invalid credentials'],
    messageForm: ["Message can't be blank"],
    channel: ["Name can't be blank"],
  }
  
  session: {
    currentUser: {
      id: 1,
      username: 'asdf',
      img_url: 'asdfasdf'
    },
    email: "example@email.com",
  }
}