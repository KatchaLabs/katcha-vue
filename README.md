# Katcha Vue

Katcha Component Library for Vue.js which is Compatible with Vue 2. (Vue3 support is under development)

If you use Vue version 3 please go to [this link](https://docs.katcha.eu/plugins).

## Installation

You can install this library via npm with:

- vue2: `npm install @katcha/vue --save`

or via yarn:

- vue2: `yarn add @katcha/vue`

or via script tag (`Vue` must be globally available)

- vue2
  ```
  <script src="https://unpkg.com/vue"></script>
  <script src="./dist/katcha-vue.min.js"></script>
  ```

#### Usage

- Basic:

  ```javascript
  <template>
      <katcha-vue site_key="YOUR_SITE_KEY"></katcha-vue>
  </template>

  <script>
    import KatchaVue from '@katcha/vue';
    export default {
      components: { KatchaVue }
    };
  </script>
  ```

- Invisible:

  ```javascript
  <template>
    <div>
        <katcha-vue site_key="YOUR_SITE_KEY" :callback="onSuccess" :invisible="true" ref="widget"></katcha-vue>

        <button @click="execute">load invisible captcha</button>
        <button @click="reset">reset captcha</button>

    </div>
  </template>

  <script>
  import KatchaVue from "@katcha/vue";
  export default {
    components: { KatchaVue },
    methods: {
        onSuccess(token) {
            console.log("Captcha Solved! token:", token);
        },
        reset() {
            this.$refs.widget.reset();
        },
        execute() {
            this.$refs.widget.execute();
        },
    },
  };
  </script>
  ```

- Invisible with promise:

  ```javascript
  <template>
    <div>
        <katcha-vue site_key="YOUR_SITE_KEY" :invisible="true" ref="widget"></katcha-vue>

        <button @click="execute">load invisible captcha with promise</button>
        <button @click="reset">reset captcha</button>

    </div>
  </template>

  <script>
  import KatchaVue from "@katcha/vue";
  export default {
    components: { KatchaVue },
    methods: {
        reset() {
            this.$refs.widget.reset();
        },
        execute() {
              this.$refs.widget.execute().then((token)=>{
                  console.log("Captcha Solved! token:", token);
              })
          },
      },
  };
  </script>
  ```

### JS API

#### Props

| Name                | Values/Type | Required | Default | Description                                                                                                    |
| ------------------- | ----------- | -------- | ------- | -------------------------------------------------------------------------------------------------------------- |
| site_key            | String      | **Yes**  | -       | Your sitekey. Please visit [Katcha](https://docs.katcha.eu) and sign up to get a sitekey.                     |
| invisible           | Boolean     | No       | false   | This specifies the visibility of the checkbox. To activate katcha in invisible mode set this option to true |
| color               | String      | No       | normal  | Color of every colored element in widget and challenge.                                                        |
| theme               | String      | No       | light   | Theme of widget and challenge.(Available options: `light`/`dark`)                                              |
| lang                | String      | No       | fa      | Language is used in widget and challenge contents.(Available options : `en`/`fa`)                              |
| callback            | Function    | NO       | null    | This function would be called after solving captcha                                                            |
| rendered_callback   | Function    | NO       | null    | This function would be called after rendering captcha                                                          |
| error_callback      | Function    | NO       | null    | This function would be called after error                                                                      |
| reset_callback      | Function    | NO       | null    | This function would be called after reseting captcha                                                           |
| expired_callback    | Function    | NO       | null    | This function would be called after expiring                                                                   |
| chlexpired_callback | Function    | NO       | null    | This function would be called after challange expiration                                                       |
| closed_callback     | Function    | NO       | null    | This function would be called after a challenge is closed by user,programmatically or expiration               |

### Methods

| Method                | Description                                                                                                 |
| --------------------- | ----------------------------------------------------------------------------------------------------------- |
| `execute()`           | Programmatically trigger a challenge request                                                                |
| `reset()`             | Reset the current challenge                                                                                 |
| `disableErrorPrint()` | Disable errors printed below the captcha box(You should handle errors yourself by setting `error_callback`) |

### FAQ

#### How can I get a sitekey?

Sign up at [Katcha](https://docs.katcha.eu) to get your sitekey. Check [documentation](https://docs.katcha.eu) for more information.

### Demo

To run the demo:

1. open this package folder
2. `cd example/`
3. `yarn && yarn serve`
   - it will start the demo app on localhost:8080
