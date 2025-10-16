# 2400032384_skill_insem1
<!DOCTYPE html>
<html>
  <head>
    <title>React Greeting Component</title>
    <script src="https:/react.development.js"></script>
    <script src="https://react-dom.development.js"></script>
  </head>

  <body>
    <div id="root"></div>

    <script type="text/babel">
      function Welcome(props) {
        return <h2>Welcome, {props.name}!</h2>;
      }

      function App() {
        return (
          <div>
            <Welcome name="Deepak" />
            <Welcome name="Priya" />
            <Welcome name="Rahul" />
          </div>
        );
      }

      ReactDOM.createRoot(document.getElementById("root")).render(<App />);
    </script>
  </body>
</html>
