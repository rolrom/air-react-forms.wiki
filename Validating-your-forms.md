## Providing validation
Field validation is made possible by providing a `rules` field to the `register` method in the following format :

```js
rules: {
    rule_key: validationCallbackMethod,
}
```

Let's say I want to make my firstname field required, I can do it like this :
```tsx
import { FormProvider, useForm, Validators } from 'air-react-forms';

const ValidationForm = () => {
    const { formContext, handleSubmit, register } = useForm();
    const formFields = {
	firstname: {
	    id: 'firstname',
	    name: 'firstname',
	    defaultValue: 'john',
	    type: 'text',
	    rules: {
		required: Validators.isRequired('This field is required'),
	    },
	},
    };

    return (
	<FormProvider context={formContext}>
	    <form onSubmit={handleSubmit(console.log)}>
		<>
		    <label htmlFor="firstname">first name</label>
		    <input type="text" {...register(formFields.firstname)} />
		</>
		<input type="submit" />
	    </form>
	</FormProvider>
    );
};
```

With this little addition to our component, users won't be able to submit the form until the firstname input passes the validation check.

> Note: In this example, we used a premade validation method, but you can provide your own validation methods. More on that in the [dedicated section](#Providing-custom-validation)

<br>
<br>

## Displaying errors
Validating your form fields is only one of two requirements for validated forms. As you've perhaps noticed, users are not yet aware of any error in their form filling values. To display said errors, you have two possibilites :

### Using the formstate value
The first way to retrieve errors is through the `formstate` value returned by the `useForm` hook, which contains an `errors` field. In the previous example, here's a quick example of the `formState` value :

```js
formState : {
    errors: {
        firstname: {
            required: 'This field is required' // If the field were valid, the required would have undefined as a value
        },
    },
}
```

Now that we know how the formState's errors field is structured, let's display the errors to our users, shall we ?
```tsx
import { FormProvider, useForm, Validators } from 'air-react-forms';

const ValidationForm = () => {
    const { formContext, formState: { errors }, handleSubmit, register } = useForm();
    const formFields = {
	firstname: {
	    id: 'firstname',
	    name: 'firstname',
	    defaultValue: 'john',
	    type: 'text',
	    rules: {
		required: Validators.isRequired('This field is required'),
	    },
	},
    };

    return (
	<FormProvider context={formContext}>
	    <form onSubmit={handleSubmit(console.log)}>
		<>
		    <label htmlFor="firstname">first name</label>
		    <input type="text" {...register(formFields.firstname)} />
                    {errors.firstname?.required && <span>{errors.firstname.required}</span>}
		</>
		<input type="submit" />
	    </form>
	</FormProvider>
    );
};
```

<br>

### Using the formContext fields object
The second, less intuitive way is to use the formContext object. This element holds data used for specific implementations (such as other hooks of our library) and contains a `fields` field, which holds the list of all registered fields. These fields are typescript classes that contain their own `errors` field which the `formState.errors` presented earlier simply bundles into an easy-to-use object.

> TL;DR : If you know exactly what you're searching for, you can directly use the field's errors field to get its errors. This method might seem counter-intuitive, but some use cases would benefit from it so I thought it necessary to at least introduce it.

Here's how to achieve this : 
```tsx
import { FormProvider, useForm, Validators } from 'air-react-forms';

const ValidationForm = () => {
    const { formContext, handleSubmit, register } = useForm();
    const { fields } = formContext;
    const formFields = {
	firstname: {
	    id: 'firstname',
	    name: 'firstname',
	    defaultValue: 'john',
	    type: 'text',
	    rules: {
		required: Validators.isRequired('This field is required'),
	    },
	},
    };

    return (
	<FormProvider context={formContext}>
	    <form onSubmit={handleSubmit(console.log)}>
		<>
		    <label htmlFor="firstname">first name</label>
		    <input type="text" {...register(formFields.firstname)} />
                    {fields.firstname?.errors?.required && <span>{fields.firstname.errors.required}</span>}
		</>
		<input type="submit" />
	    </form>
	</FormProvider>
    );
};
```

<br>
<br>

## Form submission handling
To ensure fields are valid when submitting your forms, we've included a `handleSubmit` method that triggers validation on all registered fields and prevents the field from being submitted if all fields aren't valid. Here's how to use it :

```tsx
import { FormProvider, useForm, Validators } from 'air-react-forms';

const ValidationForm = () => {
    const { formContext, handleSubmit, register } = useForm();
    const formFields = { ... };

    // This is your custom submit handling method
    const onSubmit = useCallback((formData) => {
	console.log(formData);
    }, []);

    return (
	<FormProvider context={formContext}>
	    <form onSubmit={handleSubmit(onSubmit)}>
		<>
		    <label htmlFor="firstname">first name</label>
		    <input type="text" {...register(formFields.firstname)} />
		</>
		<input type="submit" />
	    </form>
	</FormProvider>
    );
};
```

The `handleSubmit` method takes a callback method parameter (your onSubmit callback in this example). If the form is valid, the callback method is called and provided with `formData`, a bundle of the values from all registered fields neatly organised. This way, you don't have to worry about the way the form works, and only about implementing your features.

<br>
<br>

## Providing custom validation
At the beginning of this article, I said the library makes a couple of validation methods available, but specified you can provide your own validation methods. In order for me to show you how to achieve that, I need to briefly explain how validation is handled. Here we go :

Fields (and field groups, talked about in following articles) are custom classes that have a `rules` field and `validate` method that iterate over this `rules` field in the following style : 
```js
validate(): void {
    Object.entries(this.rules).forEach(([rule, validator]) => {
        this.errors[rules] = validator(...) || undefined;
    });
}
```
Values returned by these `validator` methods can either be non-empty strings, or `undefined` (`undefined` corresponding to a passed validation check.)

This means you need to provide a callback method accepting a value and returning a string if the validation criteria fails, undefined if it passes. Here's an example :

```js
const customIsRequired = (value) => (value.trim().length === 0 ? 'error' : undefined);

const customField = {
    id: 'firstname',
    name: 'firstname',
    defaultalue: 'John',
    rules: { required: validationMethod }
  };
```