# Keycloak Integration in the App

This documentation explains how Keycloak integration is implemented in the app, detailing both the backend and frontend components. 

## Backend Integration

### Overview

The backend is built using Spring Boot and integrates Keycloak for authentication and authorization. The main components involved are the `HealthCheckController`, `SecurityConfig`, and the main application class `HabitoBackendApplication`.

### Key Elements

1. **HealthCheckController**
   - **Package**: `com.habito.boundary`
   - **Imports**: 
     ```java
     import com.habito.control.HabitoService;
     import com.habito.entity.User;
     import lombok.extern.log4j.Log4j2;
     import org.springframework.http.ResponseEntity;
     import org.springframework.security.access.prepost.PreAuthorize;
     import org.springframework.web.bind.annotation.CrossOrigin;
     import org.springframework.web.bind.annotation.GetMapping;
     import org.springframework.web.bind.annotation.RequestMapping;
     import org.springframework.web.bind.annotation.RestController;
     import java.util.HashMap;
     import java.util.Map;
     ```
   - **Description**: Provides endpoints for health check, user playground, and authentication test.

    ```java
    @CrossOrigin(origins = "*")
    @RestController
    @RequestMapping("/apis")
    @Log4j2
    public class HealthCheckController {
        private final HabitoService habitoService;

        HealthCheckController(HabitoService habitoService) {
            this.habitoService = habitoService;
        }

        @GetMapping("/healthcheck")
        public ResponseEntity<Map<String, String>> healthChecker(){
            log.trace("healthcheck successful");
            Map<String, String> response = new HashMap<>();
            response.put("healthStatus", "ok");
            response.put("customMessage", "cica");
            return ResponseEntity.ok(response);
        }

        @GetMapping("/playground")
        public ResponseEntity<User> playground(){
            User user = habitoService.createRandomUser();
            return ResponseEntity.ok(user);
        }

        @GetMapping("/authTest")
        @PreAuthorize("hasRole('ROLE_USER')")
        public ResponseEntity<String> adminOnly() {
            return ResponseEntity.ok("Only authenticated users can see this.");
        }
    }
    ```

2. **SecurityConfig**
   - **Package**: `com.habito.config`
   - **Imports**:
     ```java
     import org.springframework.context.annotation.Bean;
     import org.springframework.context.annotation.Configuration;
     import org.springframework.security.config.annotation.web.builders.HttpSecurity;
     import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
     import org.springframework.security.oauth2.client.oidc.web.logout.OidcClientInitiatedLogoutSuccessHandler;
     import org.springframework.security.oauth2.client.registration.ClientRegistrationRepository;
     import org.springframework.security.web.SecurityFilterChain;
     import org.springframework.security.web.authentication.logout.LogoutSuccessHandler;
     import static org.springframework.security.config.Customizer.withDefaults;
     ```
   - **Description**: Configures security settings including OAuth2 login and resource server.

    ```java
    @Configuration
    @EnableWebSecurity
    public class SecurityConfig {

        @Bean
        public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
            http
                .authorizeHttpRequests(authorize -> authorize
                    .requestMatchers("/apis/public/**", "/apis/healthcheck").permitAll()
                    .anyRequest().authenticated()
                )
                .oauth2Login(withDefaults())
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(withDefaults()));

            return http.build();
        }

        @Bean
        public LogoutSuccessHandler oidcLogoutSuccessHandler(ClientRegistrationRepository clientRegistrationRepository) {
            OidcClientInitiatedLogoutSuccessHandler successHandler =
                new OidcClientInitiatedLogoutSuccessHandler(clientRegistrationRepository);
            successHandler.setPostLogoutRedirectUri("http://localhost:3000");
            return successHandler;
        }
    }
    ```

3. **Main Application Class**
   - **Package**: `com.habito`
   - **Imports**:
     ```java
     import org.springframework.boot.SpringApplication;
     import org.springframework.boot.autoconfigure.SpringBootApplication;
     import org.springframework.context.annotation.PropertySource;
     ```
   - **Description**: Main entry point of the Spring Boot application.

    ```java
    @SpringBootApplication
    @PropertySource("classpath:motivaa.properties")
    public class HabitoBackendApplication {

        public static void main(String[] args) {
            SpringApplication.run(HabitoBackendApplication.class, args);
        }
    }
    ```

## Frontend Integration

### Overview

The frontend is built using React and integrates Keycloak for authentication. The main components involved are `App.js`, `index.js`, `withAuth.js`, and `UserInfo.js`.

### Key Elements

1. **App.js**
   - **Imports**: 
     ```javascript
     import React from 'react';
     import withAuth from './auth/withAuth.js'; 
     import UserInfo from './components/userInfo.js'; 
     ```
   - **Description**: Main application component that fetches health check and authenticated messages.

    ```javascript
    class App extends React.Component {
      state = {
        client: null,
        message: null,
        error: null,
      };

      async componentDidMount() {
        await this.fetchHealthCheck();
        await this.fetchAuthenticatedMessage();
      }

      fetchHealthCheck = async () => {
        try {
          const response = await fetch('http://localhost:8093/apis/healthcheck');
          const body = await response.json();
          this.setState({ client: body.healthStatus });
        } catch (error) {
          console.error('Error during fetch:', error);
          this.setState({ error: 'Failed to fetch health check data.' });
        }
      };

      fetchAuthenticatedMessage = async () => {
        try {
          const response = await fetch('http://localhost:8093/apis/authTest', {
            headers: {
              Authorization: `Bearer ${this.props.keycloak.token}`,
            },
          });

          if (!response.ok) {
            throw new Error('Failed to fetch the authenticated message.');
          }

          const data = await response.text(); 
          this.setState({ message: data });
        } catch (error) {
          console.error('Error during fetch:', error);
          this.setState({ error: 'Failed to fetch authenticated message.' });
        }
      };

      render() {
        const { client, message, error } = this.state;
        return (
          <div>
            <h1>API Messages</h1>
            <UserInfo /> {/* Displaying the user info component */}
            {error && <p>Error: {error}</p>}
            {client ? <p>Health Check: {client}</p> : <p>Loading health check...</p>}
            {message ? <p>Authenticated Message: {message}</p> : <p>Loading authenticated message...</p>}
          </div>
        );
      }
    }

    export default withAuth(App);
    ```

2. **index.js**
   - **Imports**: 
     ```javascript
     import React from 'react';
     import ReactDOM from 'react-dom';
     import App from './App.js'; // Added .js extension
     import { ReactKeycloakProvider } from '@react-keycloak/web';
     import keycloak from './keycloak.js'; // Added .js extension
     ```
   - **Description**: Entry point of the React application.

    ```javascript
    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(
        <ReactKeycloakProvider authClient={keycloak} initOptions={{ onLoad: 'login-required' }}>
            <App />
        </ReactKeycloakProvider>
    );
    ```

3. **withAuth.js**
   - **Imports**: 
     ```javascript
     import React from 'react';
     import { useKeycloak } from '@react-keycloak/web';
     ```
   - **Description**: Higher-order component for wrapping components with Keycloak authentication.

    ```javascript
    function withAuth(WrappedComponent) {
      return function WrappedComponentWithAuth(props) {
        const { keycloak, initialized } = useKeycloak();

        if (!initialized) {
          return <div>Loading...</div>; // Or some loading indicator
        }

        return <WrappedComponent {...props} keycloak={keycloak} />;
      };
    }

    export default withAuth;
    ```

4. **UserInfo.js**
   - **Imports**: 
     ```javascript
     import React from 'react';
     import { useKeycloak } from '@react-keycloak/web';
     ```
   - **Description**: Component for displaying user information and login/logout buttons.

    ```javascript
    function UserInfo() {
        const { keycloak, initialized } = useKeycloak();

        if (!initialized) {
            return <div>Loading...</div>;
        }

        return (
            <div>
                {keycloak.authenticated ? (
                    <div>
                        <p>Hello, {keycloak.tokenParsed.preferred_username}</p>
                        <button onClick={() => keycloak.logout()}>Logout</button>
                    </div>
                ) : (
                    <button onClick={() => keycloak.login()}>Login</button>
                )}
            </div>
        );
    }

    export default UserInfo;
    ```

