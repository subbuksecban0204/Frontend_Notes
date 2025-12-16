
# Section 8: Using MongoDB with Mongoose

---

## **82. Section Intro**

In this section, we connect our Express application to **MongoDB** using **Mongoose**, define schemas and models, perform CRUD operations, structure the app using **MVC architecture**, improve APIs with filtering, sorting, pagination, and use advanced MongoDB features like **Aggregation Pipelines**, **Virtual Properties**, and **Middleware**.

---

## **83. Connecting Our Database with the Express App**

### `config.env`
```env
NODE_ENV=development
PORT=3000

DATABASE=mongodb+srv://jonas:<PASSWORD>@cluster0-pwikv.mongodb.net/natours?retryWrites=true
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=On0adDgBCE5ECWh6
```

---

### Install Mongoose
```bash
npm i mongoose
```

---

### `server.js`
```js
const mongoose = require('mongoose');
const dotenv = require('dotenv');

dotenv.config({ path: './config.env' });
const app = require('./app');

const DB = process.env.DATABASE.replace(
  '<PASSWORD>',
  process.env.DATABASE_PASSWORD
);

mongoose
  .connect(DB, {
    useNewUrlParser: true,
    useCreateIndex: true,
    useFindAndModify: false
  })
  .then(() => console.log('DB connection successful!'));

const port = process.env.PORT || 3000;
app.listen(port, () => {
  console.log(`App running on port ${port}...`);
});
```

---

## **84. What Is Mongoose?**

- Mongoose is an **Object Data Modeling (ODM)** library for MongoDB and Node.js  
- It provides a **higher-level abstraction** over MongoDB
- Makes database interaction **simpler and more structured**

### Features:
- Schemas to model data
- Built-in and custom validation
- Middleware (hooks)
- Easy CRUD operations
- Query helpers and aggregation

### Key Concepts:
- **Schema** → Blueprint of data structure
- **Model** → Interface to interact with database

---

## **85. Creating a Simple Tour Model**

### `models/tourModel.js`
```js
const mongoose = require('mongoose');
const slugify = require('slugify');

const tourSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: [true, 'A tour must have a name'],
      unique: true,
      trim: true
    },
    slug: String,
    duration: {
      type: Number,
      required: [true, 'A tour must have a duration']
    },
    maxGroupSize: {
      type: Number,
      required: [true, 'A tour must have a group size']
    }
  },
  {
    toJSON: { virtuals: true },
    toObject: { virtuals: true }
  }
);
```

---

### Document Middleware
```js
tourSchema.pre('save', function(next) {
  this.slug = slugify(this.name, { lower: true });
  next();
});
```

---

### Model Creation
```js
const Tour = mongoose.model('Tour', tourSchema);
module.exports = Tour;
```

---

## **86. Creating Documents and Testing the Model**

- Use `.create()` or `.save()` to insert documents
- Data is validated before saving
- Schema rules are enforced automatically

---

## **87. Intro to Back-End Architecture: MVC**

### MVC Structure
- **Model** → Data logic (Mongoose models)
- **Controller** → Business logic
- **View** → UI (not used for APIs)

This separation improves:
- Maintainability
- Scalability
- Readability

---

## **88. Refactoring for MVC**

- Move route logic into controllers
- Create separate folders:
  - `models`
  - `controllers`
  - `routes`

---

## **89. Another Way of Creating Documents**

### `controllers/tourController.js`
```js
exports.createTour = async (req, res) => {
  try {
    const newTour = await Tour.create(req.body);

    res.status(201).json({
      status: 'success',
      data: {
        tour: newTour
      }
    });
  } catch (err) {
    res.status(400).json({
      status: 'fail',
      message: err
    });
  }
};
```

---

## **90. Reading Documents**

- Use `Tour.find()` for all documents
- Use `Tour.findById()` for a single document

---

## **91. Updating Documents**

- Use `findByIdAndUpdate(id, data, options)`
- Important options:
  - `new: true`
  - `runValidators: true`

---

## **92. Deleting Documents**

```js
exports.deleteTour = async (req, res) => {
  try {
    await Tour.findByIdAndDelete(req.params.id);

    res.status(204).json({
      status: 'success',
      data: null
    });
  } catch (err) {
    res.status(404).json({
      status: 'fail',
      message: err
    });
  }
};
```

---

## **93. Modelling the Tours**

- Adding fields like:
  - price
  - ratings
  - difficulty
  - summary
  - images
- Applying validation and defaults

---

## **94. Importing Development Data**

### `dev-data/import-dev-data.js`
```bash
node dev-data/import-dev-data.js
```

- Used to bulk import JSON data
- Helpful for testing APIs

---

## **95. Making the API Better: Filtering**

```js
filter() {
  const queryObj = { ...this.queryString };
  const excludedFields = ['page', 'sort', 'limit', 'fields'];
  excludedFields.forEach(el => delete queryObj[el]);
}
```

---

## **96. Making the API Better: Advanced Filtering**

```js
filter() {
  let queryStr = JSON.stringify(queryObj);
  queryStr = queryStr.replace(
    /\b(gte|gt|lte|lt)\b/g,
    match => `$${match}`
  );

  this.query = this.query.find(JSON.parse(queryStr));
  return this;
}
```

Example:
```
?price[gte]=500
```

---

## **97. Making the API Better: Sorting**

```js
sort() {
  if (this.queryString.sort) {
    const sortBy = this.queryString.sort.split(',').join(' ');
    this.query = this.query.sort(sortBy);
  } else {
    this.query = this.query.sort('-createdAt');
  }
  return this;
}
```

---

## **98. Making the API Better: Limiting Fields**

```js
limitFields() {
  if (this.queryString.fields) {
    const fields = this.queryString.fields.split(',').join(' ');
    this.query = this.query.select(fields);
  } else {
    this.query = this.query.select('-__v');
  }
  return this;
}
```

---

## **99. Making the API Better: Pagination**

```js
paginate() {
  const page = this.queryString.page * 1 || 1;
  const limit = this.queryString.limit * 1 || 100;
  const skip = (page - 1) * limit;

  this.query = this.query.skip(skip).limit(limit);
  return this;
}
```

---

## **100. Making the API Better: Aliasing**

### `controllers/tourController.js`
```js
exports.aliasTopTours = (req, res, next) => {
  req.query.limit = '5';
  req.query.sort = '-ratingsAverage,price';
  req.query.fields =
    'name,price,ratingsAverage,summary,difficulty';
  next();
};
```

### `routes/tourRoutes.js`
```js
router
  .route('/top-5-cheap')
  .get(tourController.aliasTopTours, tourController.getAllTours);
```

---

## **101. Refactoring API Features**

### `utils/apiFeatures.js`
```js
class APIFeatures {
  constructor(query, queryString) {
    this.query = query;
    this.queryString = queryString;
  }

  filter() {}
  sort() {}
  limitFields() {}
  paginate() {}
}

module.exports = APIFeatures;
```

---

## **102. Aggregation Pipeline: Matching and Grouping**

```js
const stats = await Tour.aggregate([
  { $match: { ratingsAverage: { $gte: 4.5 } } },
  {
    $group: {
      _id: { $toUpper: '$difficulty' },
      numTours: { $sum: 1 },
      numRatings: { $sum: '$ratingsQuantity' },
      avgRating: { $avg: '$ratingsAverage' },
      avgPrice: { $avg: '$price' },
      minPrice: { $min: '$price' },
      maxPrice: { $max: '$price' }
    }
  },
  { $sort: { avgPrice: 1 } }
]);
```

---

## **103. Aggregation Pipeline: Unwinding and Projecting**

```js
const plan = await Tour.aggregate([
  { $unwind: '$startDates' },
  {
    $match: {
      startDates: {
        $gte: new Date(`${year}-01-01`),
        $lte: new Date(`${year}-12-31`)
      }
    }
  },
  {
    $group: {
      _id: { $month: '$startDates' },
      numTourStarts: { $sum: 1 },
      tours: { $push: '$name' }
    }
  },
  { $addFields: { month: '$_id' } },
  { $project: { _id: 0 } },
  { $sort: { numTourStarts: -1 } },
  { $limit: 12 }
]);
```

---

## **104. Virtual Properties**

### What is a Virtual?
- A **virtual property** is **not stored in the database**
- It is **computed dynamically** from existing fields
- Used for derived data

### Code
```js
tourSchema.virtual('durationWeeks').get(function() {
  return this.duration / 7;
});
```

### How it works:
- `durationWeeks` depends on `duration`
- Appears in JSON and objects because of:
```js
toJSON: { virtuals: true },
toObject: { virtuals: true }
```

---

## **105. Document Middleware**

Runs on individual documents.

```js
tourSchema.pre('save', function(next) {
  console.log('Will save document...');
  next();
});

tourSchema.post('save', function(doc, next) {
  console.log(doc);
  next();
});
```

---

## **106. Query Middleware**

Runs on queries like `find()`.

```js
tourSchema.pre(/^find/, function(next) {
  this.find({ secretTour: { $ne: true } });
  this.start = Date.now();
  next();
});

tourSchema.post(/^find/, function(docs, next) {
  console.log(
    `Query took ${Date.now() - this.start} milliseconds!`
  );
  next();
});
```

---

## **107. Aggregation Middleware**

```js
tourSchema.pre('aggregate', function(next) {
  this.pipeline().unshift({
    $match: { secretTour: { $ne: true } }
  });
  next();
});
```

---

## **108. Data Validation: Built-In Validators**

### Common Built-In Validators
```js
name: {
  type: String,
  required: [true, 'A tour must have a name'],
  unique: true,
  trim: true,
  maxlength: [40, 'Name too long'],
  minlength: [10, 'Name too short']
},
price: {
  type: Number,
  required: true,
  min: [0, 'Price must be above 0']
}
```

### Built-In Validators:
- `required`
- `unique`
- `min`, `max`
- `minlength`, `maxlength`
- `enum`

---

## **109. Data Validation: Custom Validators**

```js
priceDiscount: {
  type: Number,
  validate: {
    validator: function(val) {
      // this only points to current doc on NEW document creation
      return val < this.price;
    },
    message:
      'Discount price ({VALUE}) should be below regular price'
  }
}
```

# **Section 11: Modelling Data and Advanced Mongoose**

---

## **147. Section Intro**

In this section, we focus on **advanced data modelling with MongoDB & Mongoose**, including:

- Relationships between data (Embedding vs Referencing)
- Geospatial data & queries
- Virtual populate
- Nested routes
- Factory functions
- Indexing for performance
- Calculating derived data (average ratings)
- Preventing duplicate data

---

## **148. MongoDB Data Modelling**

### Key Principles
- Data modeling depends on **application needs**
- MongoDB supports:
  - **Embedding**
  - **Referencing**
- Trade-off between:
  - Read performance
  - Write complexity
  - Data duplication

(Architecture diagrams referenced from uploaded images)

---

## **149. Designing Our Data Model**

Entities:
- Tour
- User
- Review
- Location

Relationships:
- One Tour → many Reviews
- One User → many Reviews
- Tour → many Guides

---

## **150. Modelling Locations (Geospatial Data)**

### `tourModel.js`
```js
locations: [
  {
    type: {
      type: String,
      default: 'Point',
      enum: ['Point']
    },
    coordinates: [Number],
    address: String,
    description: String,
    day: Number
  }
]
```

### Explanation
- MongoDB uses **GeoJSON**
- `Point` requires:
  - `[longitude, latitude]`
- Used for:
  - Distance calculations
  - Radius searches

---

## **151. Modelling Tour Guides: Embedding**

### Embedding Users in Tours
```js
tourSchema.pre('save', async function(next) {
  const guidesPromises = this.guides.map(
    async id => await User.findById(id)
  );
  this.guides = await Promise.all(guidesPromises);
  next();
});
```

### How it works
- Guides are **copied into Tour**
- Fast reads
- Data duplication
- User updates do NOT reflect automatically

---

## **152. Modelling Tour Guides: Child Referencing**

```js
guides: [
  {
    type: mongoose.Schema.ObjectId,
    ref: 'User'
  }
]
```

### Why referencing?
- Avoid data duplication
- Keep user data centralized
- Slightly slower reads (needs populate)

---

## **153. Populating Tour Guides**

```js
tourSchema.pre(/^find/, function(next) {
  this.populate({
    path: 'guides',
    select: '-__v -passwordChangedAt'
  });
  next();
});
```

### Explanation
- Automatically replaces IDs with full user documents
- Runs on all `find()` queries

---

## **154. Modelling Reviews: Parent Referencing**

### `models/reviewModel.js`
```js
const mongoose = require('mongoose');
const Tour = require('./tourModel');

const reviewSchema = new mongoose.Schema(
  {
    review: {
      type: String,
      required: [true, 'Review can not be empty!']
    },
    rating: {
      type: Number,
      min: 1,
      max: 5
    },
    createdAt: {
      type: Date,
      default: Date.now
    },
    tour: {
      type: mongoose.Schema.ObjectId,
      ref: 'Tour',
      required: [true, 'Review must belong to a tour.']
    },
    user: {
      type: mongoose.Schema.ObjectId,
      ref: 'User',
      required: [true, 'Review must belong to a user.']
    }
  },
  {
    toJSON: { virtuals: true },
    toObject: { virtuals: true }
  }
);
```

---

## **155. Creating and Getting Reviews**

### `reviewController.js`
```js
exports.setTourUserIds = (req, res, next) => {
  if (!req.body.tour) req.body.tour = req.params.tourId;
  if (!req.body.user) req.body.user = req.user.id;
  next();
};

exports.getAllReviews = factory.getAll(Review);
exports.getReview = factory.getOne(Review);
exports.createReview = factory.createOne(Review);
exports.updateReview = factory.updateOne(Review);
exports.deleteReview = factory.deleteOne(Review);
```

---

### `app.js`
```js
app.use('/api/v1/reviews', reviewRouter);
```

---

### `handlerFactory.js`
```js
exports.getAll = Model =>
  catchAsync(async (req, res, next) => {
    let filter = {};
    if (req.params.tourId) filter = { tour: req.params.tourId };

    const features = new APIFeatures(Model.find(filter), req.query)
      .filter()
      .sort()
      .limitFields()
      .paginate();

    const doc = await features.query;

    res.status(200).json({
      status: 'success',
      results: doc.length,
      data: {
        data: doc
      }
    });
  });
```

---

## **156. Populating Reviews**

```js
reviewSchema.pre(/^find/, function(next) {
  this.populate({
    path: 'tour',
    select: 'name'
  }).populate({
    path: 'user',
    select: 'name photo'
  });
  next();
});
```

---

## **157. Virtual Populate: Tours and Reviews**

### `tourModel.js`
```js
tourSchema.virtual('reviews', {
  ref: 'Review',
  foreignField: 'tour',
  localField: '_id'
});
```

### Explanation
- Reviews are **not stored in Tour**
- Dynamically fetched when populated
- No duplication
- Excellent performance balance

---

## **158. Implementing Simple Nested Routes**

### `authController.js`
```js
exports.restrictTo = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return next(
        new AppError(
          'You do not have permission to perform this action',
          403
        )
      );
    }
    next();
  };
};
```

---

## **159. Nested Routes with Express**

### Example Routes
```js
router.use('/:tourId/reviews', reviewRouter);
```

### How it works (IMPORTANT)

#### Nested Route
```
POST /tours/abc123/reviews
GET  /tours/abc123/reviews
```

- `tourId` is passed to `reviewRouter`
- `setTourUserIds` attaches tour & user IDs automatically

#### Without Nested Routes
```
POST /reviews
```
User must manually send:
```json
{
  "tour": "abc123",
  "user": "xyz456"
}
```

Nested routes **reduce client responsibility** and **prevent errors**.

---

## **160. Adding a Nested GET Endpoint**

```js
let filter = {};
if (req.params.tourId) filter = { tour: req.params.tourId };
```

### Result
- `/reviews` → all reviews
- `/tours/:id/reviews` → reviews for that tour only

---

## **161. Factory Functions: Delete**

```js
exports.deleteOne = Model =>
  catchAsync(async (req, res, next) => {
    const doc = await Model.findByIdAndDelete(req.params.id);

    if (!doc) {
      return next(
        new AppError('No document found with that ID', 404)
      );
    }

    res.status(204).json({
      status: 'success',
      data: null
    });
  });
```

---

## **162. Factory Functions: Update and Create**

```js
exports.updateOne = Model =>
  catchAsync(async (req, res, next) => {
    const doc = await Model.findByIdAndUpdate(
      req.params.id,
      req.body,
      {
        new: true,
        runValidators: true
      }
    );

    if (!doc) {
      return next(
        new AppError('No document found with that ID', 404)
      );
    }

    res.status(200).json({
      status: 'success',
      data: { data: doc }
    });
  });

exports.createOne = Model =>
  catchAsync(async (req, res, next) => {
    const doc = await Model.create(req.body);

    res.status(201).json({
      status: 'success',
      data: { data: doc }
    });
  });
```

---

## **163. Factory Functions: Reading**

```js
exports.getOne = (Model, popOptions) =>
  catchAsync(async (req, res, next) => {
    let query = Model.findById(req.params.id);
    if (popOptions) query = query.populate(popOptions);

    const doc = await query;

    if (!doc) {
      return next(
        new AppError('No document found with that ID', 404)
      );
    }

    res.status(200).json({
      status: 'success',
      data: { data: doc }
    });
  });
```

---

## **164. Adding a `/me` Endpoint**

```js
exports.getMe = (req, res, next) => {
  req.params.id = req.user.id;
  next();
};
exports.getUser = factory.getOne(User);
```

### Purpose
- Logged-in users fetch their own profile
- Reuses existing `getUser` logic

---

## **165. Authentication & Authorization (`restrictTo`)**

### How `restrictTo('admin', 'lead-guide')` works

1. `protect` middleware verifies JWT
2. `req.user` is attached
3. `restrictTo` checks role
4. If role not allowed → **403 Forbidden**

### Example
```js
.post(
  authController.protect,
  authController.restrictTo('admin', 'lead-guide'),
  tourController.createTour
)
```

Only admins & lead-guides can create tours.

---

## **166. Importing Review and User Data**

```bash
node ./app/import_data --delete
```

- Deletes existing data
- Imports users, tours, reviews

---

## **167. Improving Read Performance with Indexes**

```js
tourSchema.index({ price: 1, ratingsAverage: -1 });
tourSchema.index({ slug: 1 });
tourSchema.index({ startLocation: '2dsphere' });
```

### Why indexes?
- Faster queries
- Essential for geospatial searches

---

## **168. Calculating Average Rating on Tours – Part 1**

```js
reviewSchema.statics.calcAverageRatings =
  async function(tourId) {
    const stats = await this.aggregate([
      { $match: { tour: tourId } },
      {
        $group: {
          _id: '$tour',
          nRating: { $sum: 1 },
          avgRating: { $avg: '$rating' }
        }
      }
    ]);

    if (stats.length > 0) {
      await Tour.findByIdAndUpdate(tourId, {
        ratingsQuantity: stats[0].nRating,
        ratingsAverage: stats[0].avgRating
      });
    } else {
      await Tour.findByIdAndUpdate(tourId, {
        ratingsQuantity: 0,
        ratingsAverage: 4.5
      });
    }
  };

reviewSchema.post('save', function() {
  this.constructor.calcAverageRatings(this.tour);
});
```

---

## **169. Calculating Average Rating – Part 2**

```js
reviewSchema.pre(/^findOneAnd/, async function(next) {
  this.r = await this.findOne();
  next();
});

reviewSchema.post(/^findOneAnd/, async function() {
  await this.r.constructor.calcAverageRatings(
    this.r.tour
  );
});
```

---

## **170. Preventing Duplicate Reviews**

```js
reviewSchema.index(
  { tour: 1, user: 1 },
  { unique: true }
);
```

### One user → one review per tour

---

## **171. Geospatial Queries: Tours Within Radius**

```js
exports.getToursWithin = catchAsync(async (req, res) => {
  const { distance, latlng, unit } = req.params;
  const [lat, lng] = latlng.split(',');

  const radius =
    unit === 'mi'
      ? distance / 3963.2
      : distance / 6378.1;

  const tours = await Tour.find({
    startLocation: {
      $geoWithin: {
        $centerSphere: [[lng, lat], radius]
      }
    }
  });

  res.status(200).json({
    status: 'success',
    results: tours.length,
    data: { data: tours }
  });
});
```

---

## **172. Geospatial Aggregation: Calculating Distances**

```js
exports.getDistances = catchAsync(async (req, res) => {
  const { latlng, unit } = req.params;
  const [lat, lng] = latlng.split(',');

  const multiplier =
    unit === 'mi' ? 0.000621371 : 0.001;

  const distances = await Tour.aggregate([
    {
      $geoNear: {
        near: {
          type: 'Point',
          coordinates: [lng * 1, lat * 1]
        },
        distanceField: 'distance',
        distanceMultiplier: multiplier
      }
    },
    {
      $project: {
        distance: 1,
        name: 1
      }
    }
  ]);

  res.status(200).json({
    status: 'success',
    data: { data: distances }
  });
});
```

---

## **173. Creating API Documentation Using Postman**

---

# **Section 13: Advanced Features – Payments, Email, File Uploads**

---

## **198. Section Intro**

In this section we implement **production-level features**:

- File uploads (images)
- Image processing
- Email sending (development & production)
- Credit card payments with Stripe
- Booking system
- Secure checkout flow
- Rendering booked tours

---

## **199. Image Uploads Using Multer: Users**

### Install Multer
```bash
npm install multer
```

### Mostly Used Multer Methods
```js
upload.single('photo')      // One file
upload.array('images', 5)  // Multiple files, same field
upload.fields([             // Multiple fields
  { name: 'imageCover', maxCount: 1 },
  { name: 'images', maxCount: 3 }
])
```

---

## **200. Configuring Multer**

📘 Reference:  
https://github.com/expressjs/multer/blob/main/README.md

---

### `userController.js`

#### Disk Storage (store directly on disk)
```js
const multerStorage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, 'public/img/users');
  },
  filename: (req, file, cb) => {
    const ext = file.mimetype.split('/')[1];
    cb(null, `user-${req.user.id}-${Date.now()}.${ext}`);
  }
});
```

---

#### Memory Storage (recommended when using Sharp)
```js
const multerStorage = multer.memoryStorage();
```

---

#### File Filter
```js
const multerFilter = (req, file, cb) => {
  if (file.mimetype.startsWith('image')) {
    cb(null, true);
  } else {
    cb(
      new AppError(
        'Not an image! Please upload only images.',
        400
      ),
      false
    );
  }
};
```

---

## **201. Saving Image Name to Database**

### `userController.js`
```js
const filteredBody = filterObj(req.body, 'name', 'email');

if (req.file) filteredBody.photo = req.file.filename;

const updatedUser = await User.findByIdAndUpdate(
  req.user.id,
  filteredBody,
  {
    new: true,
    runValidators: true
  }
);

res.status(200).json({
  status: 'success',
  data: {
    user: updatedUser
  }
});
```

---

### `userModel.js`
```js
photo: {
  type: String,
  default: 'default.jpg'
}
```

---

## **202. Resizing Images**

### `userController.js`
```js
exports.uploadUserPhoto = upload.single('photo');

exports.resizeUserPhoto = catchAsync(async (req, res, next) => {
  if (!req.file) return next();

  req.file.filename = `user-${req.user.id}-${Date.now()}.jpeg`;

  await sharp(req.file.buffer)
    .resize(500, 500)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(`public/img/users/${req.file.filename}`);

  next();
});
```

### Why memoryStorage?
- Image processed **before saving**
- No temporary files
- Better control

---

## **203. Adding Image Uploads to Form**

### `account.pug`
```pug
input.form__upload(
  type='file',
  accept='image/*',
  id='photo',
  name='photo'
)
label(for='photo') Choose new photo
```

---

### `public/js/index.js`
```js
if (userDataForm)
  userDataForm.addEventListener('submit', e => {
    e.preventDefault();

    const form = new FormData();
    form.append('name', document.getElementById('name').value);
    form.append('email', document.getElementById('email').value);
    form.append(
      'photo',
      document.getElementById('photo').files[0]
    );

    updateSettings(form, 'data');
  });
```

---

## **204. Uploading Multiple Images: Tours**

### Multer Config
```js
exports.uploadTourImages = upload.fields([
  { name: 'imageCover', maxCount: 1 },
  { name: 'images', maxCount: 3 }
]);
```

### Important Notes
```js
upload.single('image')   // req.file
upload.array('images')  // req.files
upload.fields()         // req.files.imageCover / images
```

---

### `tourRoutes.js`
```js
router.patch(
  '/:id',
  tourController.uploadTourImages
);
```

---

## **205. Processing Multiple Images**

### `tourController.js`
```js
exports.resizeTourImages = catchAsync(async (req, res, next) => {
  if (!req.files.imageCover || !req.files.images)
    return next();

  // 1) Cover image
  req.body.imageCover =
    `tour-${req.params.id}-${Date.now()}-cover.jpeg`;

  await sharp(req.files.imageCover[0].buffer)
    .resize(2000, 1333)
    .toFormat('jpeg')
    .jpeg({ quality: 90 })
    .toFile(
      `public/img/tours/${req.body.imageCover}`
    );

  // 2) Images
  req.body.images = [];

  await Promise.all(
    req.files.images.map(async (file, i) => {
      const filename =
        `tour-${req.params.id}-${Date.now()}-${i + 1}.jpeg`;

      await sharp(file.buffer)
        .resize(2000, 1333)
        .toFormat('jpeg')
        .jpeg({ quality: 90 })
        .toFile(`public/img/tours/${filename}`);

      req.body.images.push(filename);
    })
  );

  next();
});
```

---

## **206. Building a Complex Email Handler**

### `utils/email.js`
```js
const nodemailer = require('nodemailer');
const pug = require('pug');
const htmlToText = require('html-to-text');

module.exports = class Email {
  constructor(user, url) {
    this.to = user.email;
    this.firstName = user.name.split(' ')[0];
    this.url = url;
    this.from = `Jonas Schmedtmann <${process.env.EMAIL_FROM}>`;
  }

  newTransport() {
    if (process.env.NODE_ENV === 'production') {
      return nodemailer.createTransport({
        service: 'SendGrid',
        auth: {
          user: process.env.SENDGRID_USERNAME,
          pass: process.env.SENDGRID_PASSWORD
        }
      });
    }

    return nodemailer.createTransport({
      host: process.env.EMAIL_HOST,
      port: process.env.EMAIL_PORT,
      auth: {
        user: process.env.EMAIL_USERNAME,
        pass: process.env.EMAIL_PASSWORD
      }
    });
  }

  async send(template, subject) {
    const html = pug.renderFile(
      `${__dirname}/../views/email/${template}.pug`,
      {
        firstName: this.firstName,
        url: this.url,
        subject
      }
    );

    const mailOptions = {
      from: this.from,
      to: this.to,
      subject,
      html,
      text: htmlToText.fromString(html)
    };

    await this.newTransport().sendMail(mailOptions);
  }
};
```

---

## **207. Email Templates with Pug**

- Create Pug templates inside:
```
views/email/
```
Examples:
- `welcome.pug`
- `passwordReset.pug`

---

## **208. Sending Password Reset Emails**

### `email.js`
```js
async sendWelcome() {
  await this.send(
    'welcome',
    'Welcome to the Natours Family!'
  );
}

async sendPasswordReset() {
  await this.send(
    'passwordReset',
    'Your password reset token (valid for only 10 minutes)'
  );
}
```

---

### `authController.js`
```js
exports.forgotPassword = catchAsync(async (req, res, next) => {
  const user = await User.findOne({
    email: req.body.email
  });

  if (!user) {
    return next(
      new AppError(
        'There is no user with email address.',
        404
      )
    );
  }

  const resetToken = user.createPasswordResetToken();
  await user.save({ validateBeforeSave: false });

  try {
    const resetURL = `${req.protocol}://${req.get(
      'host'
    )}/api/v1/users/resetPassword/${resetToken}`;

    await new Email(user, resetURL)
      .sendPasswordReset();

    res.status(200).json({
      status: 'success',
      message: 'Token sent to email!'
    });
  } catch (err) {
    user.passwordResetToken = undefined;
    user.passwordResetExpires = undefined;
    await user.save({ validateBeforeSave: false });

    return next(
      new AppError(
        'There was an error sending the email.',
        500
      )
    );
  }
});
```

---

### Note
- **Mailtrap.io** → testing emails
- No real emails sent
- Safe sandbox

---

## **209. Using SendGrid for Real Emails**

### Steps
1. Go to **sendgrid.com**
2. Create account
3. Choose **SMTP Relay**
4. Copy username & password
5. Add to `.env`:
```env
SENDGRID_USERNAME=
SENDGRID_PASSWORD=
```

### Mailsac
Used to:
- Receive test emails
- Verify reset links
- Validate delivery

---

## **210. Credit Card Payments with Stripe**

### What Stripe Does
- Secure payment processing
- Handles cards, wallets, UPI
- No UI focus

### Stripe UI Options
1. **Stripe Checkout**
2. **Stripe Elements**

---

## **211. Integrating Stripe into Back-End**

### `bookingRoutes.js`
```js
router.use(authController.protect);

router.get(
  '/checkout-session/:tourId',
  bookingController.getCheckoutSession
);
```

---

### `bookingController.js`
```js
const stripe = require('stripe')(
  process.env.STRIPE_SECRET_KEY
);

exports.getCheckoutSession = catchAsync(async (req, res) => {
  const tour = await Tour.findById(req.params.tourId);

  const session =
    await stripe.checkout.sessions.create({
      payment_method_types: ['card'],
      success_url: `${req.protocol}://${req.get(
        'host'
      )}/my-tours/?tour=${req.params.tourId}&user=${
        req.user.id
      }&price=${tour.price}`,
      cancel_url: `${req.protocol}://${req.get(
        'host'
      )}/tour/${tour.slug}`,
      customer_email: req.user.email,
      client_reference_id: req.params.tourId,
      line_items: [
        {
          name: `${tour.name} Tour`,
          description: tour.summary,
          images: [
            `https://www.natours.dev/img/tours/${tour.imageCover}`
          ],
          amount: tour.price * 100,
          currency: 'usd',
          quantity: 1
        }
      ]
    });

  res.status(200).json({
    status: 'success',
    session
  });
});
```

---

## **212. Processing Payments on Front-End**

### `tour.pug`
```pug
if user
  button.btn.btn--green#book-tour(
    data-tour-id=`${tour.id}`
  ) Book tour now!
else
  a.btn.btn--green(href='/login') Log in
```

---

### `public/js/stripe.js`
```js
const stripe = Stripe(
  'pk_test_BUkd0ZXAj6m0q0jMyRgBxNns00PPtgvjjr'
);

export const bookTour = async tourId => {
  const session = await axios(
    `/api/v1/bookings/checkout-session/${tourId}`
  );

  await stripe.redirectToCheckout({
    sessionId: session.data.session.id
  });
};
```

---

## **213. Modelling the Bookings**

### `bookingModel.js`
```js
const bookingSchema = new mongoose.Schema({
  tour: {
    type: mongoose.Schema.ObjectId,
    ref: 'Tour',
    required: true
  },
  user: {
    type: mongoose.Schema.ObjectId,
    ref: 'User',
    required: true
  },
  price: Number,
  createdAt: {
    type: Date,
    default: Date.now
  },
  paid: {
    type: Boolean,
    default: true
  }
});

bookingSchema.pre(/^find/, function(next) {
  this.populate('user').populate({
    path: 'tour',
    select: 'name'
  });
  next();
});
```

---

## **214. Creating New Bookings on Checkout Success**

⚠️ **Temporary & insecure method**  
(Real apps use Stripe Webhooks)

```js
exports.createBookingCheckout = catchAsync(
  async (req, res, next) => {
    const { tour, user, price } = req.query;

    if (!tour && !user && !price) return next();

    await Booking.create({ tour, user, price });

    res.redirect(req.originalUrl.split('?')[0]);
  }
);
```

---

## **215. Rendering a User’s Booked Tours**

### `viewRoutes.js`
```js
router.get(
  '/my-tours',
  bookingController.createBookingCheckout,
  authController.protect,
  viewsController.getMyTours
);
```

### `account.pug`
```pug
+navItem('/my-tours', 'My bookings', 'briefcase')
```

---

## **216. Finishing the Bookings API**

### `bookingController.js`
```js
exports.createBooking = factory.createOne(Booking);
exports.getBooking = factory.getOne(Booking);
exports.getAllBookings = factory.getAll(Booking);
exports.updateBooking = factory.updateOne(Booking);
exports.deleteBooking = factory.deleteOne(Booking);
```

---

## **217. Final Considerations**

---

# **Section 14: Setting Up Git and Deployment**

---

## **218. Section Intro**

In this section we prepare our application for **production deployment**.  
We cover:

- Git & GitHub fundamentals
- Preparing code for production
- Deploying to Heroku
- HTTPS & secure cookies
- Graceful shutdown (SIGTERM)
- CORS
- Stripe Webhooks (secure payments)
- Production best practices

---

## **219. Setting Up Git and GitHub**
## **220. Git Fundamentals**
## **221. Pushing to GitHub**

### Git Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
git --version
```

---

### Basic Git Commands (Most Used)

#### Initialize Repository
```bash
git init
```

#### Check Status
```bash
git status
```

#### Add Files
```bash
git add file.js
git add .
```

#### Commit Changes
```bash
git commit -m "Initial commit"
```

---

### Branching Commands
```bash
git branch                 # list branches
git branch dev             # create branch
git checkout dev           # switch branch
git checkout -b feature    # create + switch
```

---

### Remote Repository (GitHub)

```bash
git remote add origin https://github.com/user/repo.git
git remote -v
```

---

### Push & Pull
```bash
git push origin main
git pull origin main
```

---

### Advanced & Useful Commands

```bash
git log --oneline
git diff
git stash
git stash pop
git reset --hard HEAD
git rm file.js
git clone <repo-url>
```

---

### Git Ignore
`.gitignore`
```
node_modules/
.env
config.env
```

⚠️ **Never commit environment files**

---

## **222. Preparing Our App for Deployment**

### Enable Compression
```js
const compression = require('compression');
app.use(compression());
```

✅ Reduces response size  
✅ Improves performance

---

### Remove Sensitive Console Logs
- Remove logs exposing:
  - Tokens
  - Passwords
  - Secrets
- Keep only necessary logs

---

### Creating a Reusable Base URL

❌ Hardcoded URLs
```js
http://localhost.com/app/v1/tours
http://localhost.com/app/v1/users
```

✅ Use environment variable
```env
BASE_URL=http://localhost.com
```

```js
const BASE_URL = process.env.BASE_URL;

`${BASE_URL}/app/v1/tours`
`${BASE_URL}/app/v1/users`
`${BASE_URL}/app/v1/bookings`
`${BASE_URL}/app/v1/places`
```

✔️ Easy environment switching  
✔️ Cleaner code  
✔️ Production ready

---

## **223. Deploying Our App to Heroku (CLI – End to End)**

### 1. Login
```bash
heroku login
```

---

### 2. Navigate to Project
```bash
cd your-nodejs-project
```

---

### 3. Initialize Git
```bash
git init
git add .
git commit -m "Initial commit"
```

---

### 4. Create Heroku App
```bash
heroku create
```

---

### 5. Deploy
```bash
git push heroku main
```

(or)
```bash
git push heroku master
```

---

### 6. Open App
```bash
heroku open
```

---

### 7. View Logs
```bash
heroku logs --tail
```

---

### 8. Set Environment Variables
```bash
heroku config:set NODE_ENV=production
heroku config:set JWT_SECRET=secret
heroku config:set DATABASE_URL=xxx
```

Check:
```bash
heroku config
```

---

### 9. Rename App (Optional)
```bash
heroku apps:rename new-name
```

---

### 10. Restart App
```bash
heroku restart
```

---

### 11. Troubleshooting
```bash
heroku ps
heroku local
heroku logs --tail
```

---

## **224. Testing for Secure HTTPS Connections**

### `authController.js`
```js
res.cookie('jwt', token, {
  expires: new Date(
    Date.now() +
      process.env.JWT_COOKIE_EXPIRES_IN *
        24 *
        60 *
        60 *
        1000
  ),
  httpOnly: true,
  secure:
    req.secure ||
    req.headers['x-forwarded-proto'] === 'https'
});
```

---

### Why `trust proxy` is needed
```js
app.enable('trust proxy');
```

#### Explanation
- Heroku uses a proxy
- HTTPS is terminated before reaching Node
- `x-forwarded-proto` tells original protocol
- Ensures cookies are **secure in production**

---

## **225. Responding to a SIGTERM Signal**

### What is SIGTERM?
- Signal sent by hosting providers (Heroku)
- Means: **"App is about to shut down"**

---

### Why handle SIGTERM?
❌ Abrupt shutdown → dropped requests  
✅ Graceful shutdown → finish ongoing requests

---

### `server.js`
```js
process.on('SIGTERM', () => {
  console.log('👋 SIGTERM RECEIVED. Shutting down gracefully');

  server.close(() => {
    console.log('💥 Process terminated!');
  });
});
```

---

### End-to-End Flow
1. Heroku sends SIGTERM
2. Node catches it
3. Server stops accepting new requests
4. Existing requests finish
5. Process exits safely

---

## **226. Implementing CORS**

### What is CORS?
**Cross-Origin Resource Sharing**

Browser blocks requests when:
```
frontend.com → api.backend.com
```

Unless backend allows it.

---

### Install CORS
```bash
npm install cors
```

---

### Basic Usage
```js
const cors = require('cors');
app.use(cors());
```

Allows:
```
Access-Control-Allow-Origin: *
```

---

### Restrict Origin
```js
app.use(
  cors({
    origin: 'https://www.natours.com'
  })
);
```

---

### Preflight Requests
```js
app.options('*', cors());
app.options('/api/v1/tours/:id', cors());
```

---

### package.json
```json
"start:prod": "NODE_ENV=production nodemon server.js"
```

---

## **227. Finishing Payments with Stripe Webhooks**

### Why Webhooks?
❌ Redirect-based booking → insecure  
✅ Webhooks → Stripe confirms payment

---

### Stripe Webhook Handler

### `bookingController.js`
```js
exports.webhookCheckout = (req, res, next) => {
  const signature =
    req.headers['stripe-signature'];

  let event;

  try {
    event = stripe.webhooks.constructEvent(
      req.body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET
    );
  } catch (err) {
    return res
      .status(400)
      .send(`Webhook error: ${err.message}`);
  }

  if (event.type === 'checkout.session.completed')
    createBookingCheckout(event.data.object);

  res.status(200).json({ received: true });
};
```

---

### Important: Raw Body Required

### `app.js`
```js
app.post(
  '/webhook-checkout',
  bodyParser.raw({
    type: 'application/json'
  }),
  bookingController.webhookCheckout
);
```

⚠️ Must be **before body-parser.json()**

---

### User Alert System

#### `base.pug`
```pug
body(data-alert=`${alert ? alert : ''}`)
```

---

#### `viewController.js`
```js
exports.alerts = (req, res, next) => {
  const { alert } = req.query;

  if (alert === 'booking')
    res.locals.alert =
      "Your booking was successful! Please check your email.";

  next();
};
```

---

#### `public/js/alert.js`
```js
export const showAlert = (type, msg, time = 7) => {
  const markup =
    `<div class="alert alert--${type}">${msg}</div>`;
  document
    .querySelector('body')
    .insertAdjacentHTML('afterbegin', markup);

  setTimeout(() => {
    document.querySelector('.alert')?.remove();
  }, time * 1000);
};
```

---

## **Final Summary – Section 14**


---

# **Node.js Architecture (Commonly Used)**

## **1. Event-Driven, Non-Blocking I/O (Core Node.js)**
- Node.js runs on **single-thread**
- Uses **event loop**
- Handles many requests without blocking

This is the **runtime architecture**.

---

## **2. Application Architecture: MVC (Most Common)**

Most production Node.js apps follow **MVC**:

### **MVC Layers**
```
Client → Routes → Controllers → Models → Database
```

| Layer | Responsibility |
|-----|---------------|
| **Route** | Receives request & decides which controller |
| **Controller** | Business logic |
| **Model** | Data schema + DB logic |
| **View** | UI (optional, APIs usually skip this) |

✔ This is exactly what your course follows.

---

# **Example: CREATE Operation (CRUD) Using MVC**

We’ll build a **simple “Create User” API**.

---

## **Folder Structure**
```
project/
│
├── app.js
├── server.js
│
├── routes/
│   └── userRoutes.js
│
├── controllers/
│   └── userController.js
│
├── models/
│   └── userModel.js
│
└── config.env
```

---

## **1️⃣ Model Layer – Data Structure**

### `models/userModel.js`
```js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'User must have a name']
  },
  email: {
    type: String,
    required: [true, 'User must have an email'],
    unique: true
  }
});

const User = mongoose.model('User', userSchema);

module.exports = User;
```

### What this does
- Defines **how data looks**
- Adds **validation**
- Creates MongoDB collection: `users`

---

## **2️⃣ Controller Layer – Business Logic**

### `controllers/userController.js`
```js
const User = require('../models/userModel');

exports.createUser = async (req, res) => {
  try {
    // Create user in DB
    const newUser = await User.create(req.body);

    res.status(201).json({
      status: 'success',
      data: {
        user: newUser
      }
    });
  } catch (err) {
    res.status(400).json({
      status: 'fail',
      message: err.message
    });
  }
};
```

### What this does
- Receives data from request
- Talks to **Model**
- Sends response to client

---

## **3️⃣ Route Layer – URL Mapping**

### `routes/userRoutes.js`
```js
const express = require('express');
const userController = require('../controllers/userController');

const router = express.Router();

router.post('/', userController.createUser);

module.exports = router;
```

### What this does
- Listens for:
```
POST /api/v1/users
```
- Forwards request to controller

---

## **4️⃣ App Configuration**

### `app.js`
```js
const express = require('express');
const userRouter = require('./routes/userRoutes');

const app = express();

// Middleware to read JSON body
app.use(express.json());

// Routes
app.use('/api/v1/users', userRouter);

module.exports = app;
```

---

## **5️⃣ Server & Database Connection**

### `server.js`
```js
const mongoose = require('mongoose');
const dotenv = require('dotenv');

dotenv.config({ path: './config.env' });

const app = require('./app');

mongoose
  .connect(process.env.DATABASE)
  .then(() => console.log('DB connected'));

const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

---

## **6️⃣ Environment Variables**

### `config.env`
```env
DATABASE=mongodb://localhost:27017/testDB
```

---

# **How CREATE Operation Works (End-to-End Flow)**

Let’s say you send a request:

### **Request**
```http
POST /api/v1/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com"
}
```

---

## **Step-by-Step Execution**

### **Step 1: Client Sends Request**
- Browser / Postman / Frontend sends POST request

---

### **Step 2: Express Receives Request**
```js
app.use('/api/v1/users', userRouter);
```
➡ Request goes to `userRoutes.js`

---

### **Step 3: Route Matches**
```js
router.post('/', userController.createUser);
```
➡ Calls `createUser()`

---

### **Step 4: Controller Executes**
```js
const newUser = await User.create(req.body);
```
- `req.body` contains JSON data
- Mongoose validates schema
- MongoDB inserts document

---

### **Step 5: Model Saves Data**
- MongoDB creates a document
- Returns saved user

---

### **Step 6: Response Sent**
```json
{
  "status": "success",
  "data": {
    "user": {
      "_id": "...",
      "name": "John Doe",
      "email": "john@example.com"
    }
  }
}
```

---

# **How Node.js Handles This Internally**

### Event Loop Flow
1. Request arrives
2. Node delegates DB operation (non-blocking)
3. Event loop continues serving other requests
4. DB finishes → callback resolves Promise
5. Response sent

✔ Single thread  
✔ High performance  
✔ Scalable  

---

# **Why MVC Is Used in Node.js**

✅ Separation of concerns  
✅ Easy maintenance  
✅ Scalable for teams  
✅ Industry standard  

---

# **Summary**

| Aspect | Explanation |
|------|------------|
| Runtime architecture | Event-driven, non-blocking |
| App architecture | MVC |
| CRUD create | Route → Controller → Model |
| Performance | Async & non-blocking |
| Best practice | MVC + async/await |

---