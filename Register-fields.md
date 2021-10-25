One of the key concepts in our library is to register your form fields into the hook. This makes its value available for both your custom components and the library, offering you an easy validation process.

> Note : Each field is **required** to have a unique name as a key for the registration process. If you provide multiple elements with the same name, the former will be replaced with the latter.

```jsx
import { FormProvider, useForm } from 'air-react-forms';

const BasicForm = () => {
    const { formContext, register } = useForm();
    
    const formFields = {
        firstname: { name: 'firstname', id: 'firstname', type: 'text', defaultValue: 'john' },
	lastname: { name: 'lastname', id: 'lastname', type: 'text', defaultValue: 'doe' },
    };
    
    return (
        <FormProvider context={formContext}>
            <form>
                <input {...register(formFields.firstname)} />
                <input {...register(formFields.lastname)} />
                <input type="submit" />
            </form>
        </FormProvider>
    );
};
```


You may have noticed we only provided the result of the register method. That's because the register method returns a lot of elements. Here's the list of values returned : 

| Name | Type | Description |
| --- | --- | --- |
| id | string | The input's id. |
| name | string | The input's name. |
| rules | object | The input's validation rules, if it has any. |
| type | string | The input's type if it was provided. If not, defaults to 'text'. |
| defaultValue | string | The input's defaultValue if it was provided. If not, defaults to an empty string. |
| ref | method | A [React ref callback](https://fr.reactjs.org/docs/refs-and-the-dom.html#callback-refs) |

This example showed you the bare minimum you can do with this library. In the next section, we'll discuss how to validate our fields using validation rules.

## Next up : [Validating your form](Validating-your-form)