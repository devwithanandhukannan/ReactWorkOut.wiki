# First install it:
```
npm install cors
```

Then in your server file:

```
const express = require('express');
const cors = require('cors');

const app = express();

app.use(cors()); // allows all origins by default

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```
# If you want to restrict it (recommended for production)
```
app.use(cors({
  origin: 'http://localhost:5173', // your frontend URL
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  credentials: true
}));
```