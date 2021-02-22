- [Exercise 1 - Cooking w/Redux](https://github.com/learn-co-students/quote-maker-react-lab-online-web-sp-000/tree/solution/src)
- [Exercise 2 - Form bands](https://github.com/learn-co-students/building-forms-lab-online-web-sp-000/tree/solution/src)
- [Exercise 3 - Delete](https://github.com/learn-co-students/redux-delete-lab-online-web-sp-000/tree/master/src)

> containers can end up anywhere in an app, even nested way down the component tree. This setup can feel a bit counterintuitive initially since we could have a presentational component that has a container component as a child, but the benefit is that none of the non-container components have any code related to Redux! They're just firing props!
```js
//index.js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
import rootReducer from './reducers/rootReducer';

import { Provider } from 'react-redux';
import { createStore } from 'redux';

const store = createStore(
	rootReducer, 
	window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
);


ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
document.getElementById('root')
);
```
```js
//App.js
import React, { Component } from 'react';
import RestaurantsContainer from './containers/RestaurantsContainer';

class App extends Component {
  render() {
    return (
      <div className="App">
        <RestaurantsContainer />
      </div>
    );
  }
};

export default App;
```
#### Containers
```js
//containers/RestaurantsContainer.js
import React, { Component } from 'react';
import RestaurantInput from '../components/restaurants/RestaurantInput'
import Restaurants from '../components/restaurants/Restaurants'
import { connect } from 'react-redux'

class RestaurantsContainer extends Component {
  render() {
    return (
      <div>
        <RestaurantInput addRestaurant={this.props.addRestaurant}/>
        <Restaurants
          restaurants={this.props.restaurants}
          deleteRestaurant={this.props.deleteRestaurant}
        />
      </div>
    );
  }
}

const mapStateToProps = state => {
  return { restaurants: state.restaurants }
}
  
const mapDispatchToProps = dispatch => ({
  addRestaurant: text => dispatch({type: 'ADD_RESTAURANT', text}),
  deleteRestaurant: id => dispatch({type: 'DELETE_RESTAURANT', id})
})

export default connect(mapStateToProps, mapDispatchToProps)(RestaurantsContainer)
```
```js
//containers/ReviewsContainer.js
import React, { Component } from 'react';
import ReviewInput from '../components/reviews/ReviewInput';
import Reviews from '../components/reviews/Reviews';
import { connect } from 'react-redux'

class ReviewsContainer extends Component {

  render() {
    return (
      <div>
      	<hr/>
      	Reviews
        <ReviewInput addReview={this.props.addReview} restaurantId={this.props.restaurantId} />
        <Reviews reviews={this.props.reviews} restaurantId={this.props.restaurantId} deleteReview={this.props.deleteReview} />
      </div>
    )
  }
}

const mapDispatchToProps = dispatch => {
	return {
		addReview: review => dispatch({type: 'ADD_REVIEW', review}),
    deleteReview: id => dispatch({type: 'DELETE_REVIEW', id})
	}
}

const mapStoreToProps = state => {
	return {
		reviews: state.reviews
	}
}

export default connect(mapStoreToProps, mapDispatchToProps)(ReviewsContainer);
```
```js
//containers/rootReducer.js
```
#### Reducers
```js
//reducers/manageRestaurants.js
import cuid from 'cuid';
export const cuidF = cuid;

function manageRestaurants(state=[], action) {
	switch(action.type) {

		case 'ADD_RESTAURANT':
			return [...state, {text: action.text, id: cuidF()}];

		case 'DELETE_RESTAURANT':
			console.log(action)
			console.log(state)
			return [...state.filter( r => r.id !== action.id)];

		default:
			return state;
	}
}

export default manageRestaurants;
```
```js
//reducers/manageReviews.js
import cuid from 'cuid';
export const cuidF = cuid;

function manageReviews(state=[], action) {
	switch(action.type) {

		case 'ADD_REVIEW':
			const review = {text: action.review.text, restaurantId: action.review.restaurantId, id: cuidF()}
			return [...state, review ];

		case 'DELETE_REVIEW':
			return [...state.filter( r => r.id !== action.id)];

		default:
			return state;
	}
}

export default manageReviews;
```
```js
//reducers/rootReducer.js
import { combineReducers } from "redux";
import manageRestaurants from "./manageRestaurant";
import manageReviews from "./manageReview";

const rootReducer = combineReducers({
  restaurants: manageRestaurants,
  reviews: manageReviews
});

export default rootReducer;
```
#### Components
```js
//components/restaurants/RestaurantInput.js
import React, { Component } from 'react';

class RestaurantInput extends Component {
	state = {
		text: ''
	}

	handleSubmit = (e) => {
		e.preventDefault()
		this.props.addRestaurant(this.state.text)
		this.setState({
			text:''
		})
	}

	handleChange = (e) => {
		this.setState({
			text: e.target.value
		})
	}

	render() {
	  return (
	    <form onSubmit={this.handleSubmit}>
	    	<input type='text' onChange={this.handleChange} />
     		<input type='submit' value='Submit' />
	    </form>
	  );
	}

};

export default RestaurantInput;
```
```js
//components/restaurants/Restaurants.js
import React, { Component } from 'react';
import Restaurant from './Restaurant';

class Restaurants extends Component {

  render() {
  	const restaurants = this.props.restaurants.map(r => {
			return (
				<Restaurant 
					restaurant={r} 
					key={r.id} 
					deleteRestaurant={this.props.deleteRestaurant} 
				/>
			)
		})
		
    return(
      <div>{restaurants}</div>
    );
  }
};

export default Restaurants;
```
```js
//components/restaurants/Restaurant.js
import React, { Component } from 'react';
import ReviewsContainer from '../../containers/ReviewsContainer'

class Restaurant extends Component {

  handleOnClick = (e) => {
    e.preventDefault()
    this.props.deleteRestaurant(this.props.restaurant.id);
  }

  render() {
    const { restaurant } = this.props;

    return (
      <div>
        <li>
          {restaurant.text}
          <button onClick={this.handleOnClick}> X </button>
          <ReviewsContainer restaurant={restaurant} restaurantId={restaurant.id}/>
        </li>
      </div>
    );
  }
};

export default Restaurant;

```
```js
//components/reviews/ReviewInput.js
import React, { Component } from 'react';
import Reviews from './Reviews';

class ReviewInput extends Component {

	state = {
		text: ''
	}

	handleChange = (e) => {
		this.setState({
			text: e.target.value
		})
	}

	handleSubmit = (e) => {
		e.preventDefault()
		this.props.addReview({text: this.state.text, restaurantId: this.props.restaurantId})
		this.setState({
			text:''
		})
	}

  render() {
  	
    return (
      <div>
        <form onSubmit={this.handleSubmit}>
        	<input type='text' onChange={this.handleChange} />
        	<input type='submit' />
        </form>
      </div>
    );
  }
};

export default ReviewInput;

```
```js
//components/reviews/Reviews.js
import React, { Component } from 'react';
import Review from './Review';

class Reviews extends Component {
  render() {
  	const { reviews, restaurantId, deleteReview } = this.props;
    const associatedReviews = reviews.filter(review => review.restaurantId === restaurantId);
    
    const reviewList = associatedReviews.map((review, index) => {
      return <Review key={index} review={review} deleteReview={deleteReview} />
    })

    return (
      <ul>
        {reviewList}
      </ul>
    );
  }
};

export default Reviews;
```
```js
//components/reviews/Review.js
import React, { Component } from 'react';

class Review extends Component {

  render() {
    const { review, deleteReview } = this.props;
    return (
      <div>
        <li>
          {review.text}
        </li>
        <button onClick={() => deleteReview(review.id)}> X </button>
      </div>
    );
  }

};

export default Review;
```
