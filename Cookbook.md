### ractive-routes recipes

### ractive-routes recipes

#### Simple route declaration.
```html
<main>
  <Router base="/">
    <Route path="/">
      <Home></Home>
    </Route>
    <Route path="/about">
      <About></About>
    </Route>
  </Router>
</main>
<script type="text/ecmascript">
  /* Component Code here */
</script>
```

_Said component code_
```es6
let Routing = require( 'ractive-routes' );
let Home    = require( './components/home.html' );
let About   = require( './components/about.html' );

component.exports = {
  components: { Router: Routing.Router, Route: Routing.Route, Home, About}
}
```