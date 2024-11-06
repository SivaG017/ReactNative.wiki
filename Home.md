# React Native and it's Basic

![](https://www.pngitem.com/pimgs/m/514-5142665_react-native-transparent-react-native-logo-png-png.png)

React Native is an **open-source framework** developed by **Facebook** (now Meta) for building mobile applications using JavaScript and React. In 2013 React Native was born out of an internal hackathon at Facebook. Then 2015 React Native was officially announced and released at React Conf in March 2015.  With React Native, you can write applications for **iOS and Android** using a single codebase, reducing the need to write separate native code for each platform.

## Why React Native?
* **Cross-Platform Development:** React Native allows you to write once and run on *both iOS and Android* with minimal code changes, helping to save * development time and effort.
* **Native Performance:** React Native components are compiled into native platform components, offering _near-native performance_ and user experience.
* **JavaScript and React:** If you're familiar with JavaScript and React (a popular library for building web UIs), you'll find React Native relatively easy to learn.

## Key Concepts in React Native
Here are some key concepts that form the foundation of React Native development:

### 1. Components

![image](https://github.com/user-attachments/assets/4a4ca58d-dba1-4987-bb6c-28fdfd1f8340)

In React Native, like in React for the web, the building blocks of the app are components. Components are JavaScript functions or classes that return UI elements.

**Functional Components:**

The preferred way to write React Native components, as they are easier to understand and maintain. They are simple JavaScript functions that return JSX (JavaScript XML) elements.

![image](https://github.com/user-attachments/assets/6aad91c5-3706-4940-9586-40d12516405e)

**Class Components:**

These were the standard way to write components before React introduced Hooks. Class components have more boilerplate code, especially when it comes to managing state or lifecycle methods.

![image](https://github.com/user-attachments/assets/4cd88f33-2d22-485d-b712-57b13943cfe1)


### 2. JSX (JavaScript XML)
React Native uses JSX, a syntax extension for JavaScript that looks like HTML but is actually a representation of the UI structure in JavaScript.

![image](https://github.com/user-attachments/assets/d8ab9751-35c6-4b62-ad41-ee774ed6e9da)


In JSX, the HTML tags (<View>, <Text>, etc.) are React Native components. You write JSX in your components, and React Native converts it to native code for iOS and Android.

### 3. State and Props

**State:** This is used to store data that can change over time in a component. State is typically used for things like user input, server data, or UI changes.
![image](https://github.com/user-attachments/assets/d350e79b-6af7-4ddb-91a6-cc58a2bcc66f)

**Props:** These are inputs that are passed to components from their parent components. Props allow components to be dynamic and customizable.

![image](https://github.com/user-attachments/assets/b4b9b19a-54a9-4837-939b-fcee10b9c6ff)


### 4. Styles in React Native

React Native uses a similar approach to styling as CSS, but instead of using stylesheets, you define styles directly in JavaScript using **StyleSheet.create()**.

![image](https://github.com/user-attachments/assets/115ec6ad-74da-4ff1-9c82-1ca2344fb32b)

### 5. Navigation in React Native

For multi-screen apps, React Native offers navigation solutions. The most popular library for navigation is React Navigation.

* **Stack Navigation:** Allows you to navigate between screens in a stack (like a web browser’s back and forward buttons).
* **Tab Navigation:** Uses tabs to allow navigation between different sections of the app.
* **Drawer Navigation:** Provides a sliding menu from the side.

Example of Stack Navigation with react-navigation:

![image](https://github.com/user-attachments/assets/01e8c3bb-4baf-4cfe-9d47-6b237101fa8c)

![image](https://github.com/user-attachments/assets/71b7b55d-35cb-4285-896d-1cfad090fc23)
![image](https://github.com/user-attachments/assets/26637063-7742-41c4-9e73-2fe8632f79b2)

### 6. React Native CLI vs Expo

**React Native CLI:** The standard way of creating a React Native app. With this, you have full control over native code but may need to configure a development environment for Android and iOS.

![image](https://github.com/user-attachments/assets/5095c62e-175c-4d0c-be3e-a23dde1f4232)

**Expo:** A set of tools and services built around React Native that allows you to quickly develop apps without needing to deal with native code directly. It comes with a lot of pre-configured features and works well for beginners.

![image](https://github.com/user-attachments/assets/84e63d2a-965f-4247-aca0-5e22a809eed3)


Expo is excellent for rapid development but may be limited in customizing certain native features compared to the React Native CLI.

### 7. Hot Reloading and Fast Refresh

React Native offers Hot Reloading and Fast Refresh for a smooth development experience. When you make changes to the code, the app automatically reloads with those changes applied, without requiring you to restart the entire app. This significantly improves productivity.

## Example of a Simple React Native App
Here's a simple React Native app that displays a button, which when pressed, increments a counter.

![image](https://github.com/user-attachments/assets/08a8f3ab-dc19-4666-abbe-fe13d7aec865)

## Advantages of React Native
**Cross-platform:** Write once and run on both Android and iOS.

**Faster development:** Thanks to features like Hot Reloading and the rich ecosystem.

**Native performance:** React Native compiles to native components for a high-quality user experience.

**Large community:** React Native has a large community with many libraries, plugins, and tools to help speed up development.

## Disadvantages of React Native
**Performance:** While React Native offers near-native performance, it may not match the performance of fully native apps for very resource-intensive tasks.

**Learning curve:** Developers familiar with React for web development may still need to learn mobile-specific concepts like navigation, gestures, and device APIs.

### Conclusion
React Native is an excellent choice for building cross-platform mobile apps with a single codebase. By leveraging React's declarative style and powerful JavaScript ecosystem, developers can create performant and maintainable apps for both Android and iOS. Whether you're a web developer looking to expand into mobile development or an experienced mobile developer, React Native provides a rich toolset to build robust mobile applications efficiently.

### Reference Links

* [Official Documentation](https://reactnative.dev/docs/getting-started)
* [Packages](https://www.npmjs.com/package/package)

Thanks

SK

 