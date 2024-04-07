# Features

A minimal roundtrip of the data flow can cover all features of this showcase.
The roundtrip will follow the service order listed below:

```
citizen > registration-office > land-registry-office > construction-office
```

Each subsequent service will utilize data from the previous one.
The servers associated with the server can be found here: https://github.com/guddii/DSWS#usage

## Roundtrip

The examples used in this showcase roundtrip used:

- https://showcase-solid-citizen.vercel.app/ as citizen service
- https://showcase-solid-registration-office.vercel.app/ as registration-office service
- https://showcase-solid-land-registry-office.vercel.app/ as land-registry-office service
- https://showcase-solid-construction-office.vercel.app/ as construction-office service

The citizen identity used in the examples was https://id.inrupt.com/guddii.

<details>

<summary>Verify and initialize the storage</summary>

![](./images/00.png)
![](./images/01.png)
![](./images/02.png)
![](./images/03.png)

</details>

<details>

<summary>Manually fill main data</summary>

![](./images/04.png)
![](./images/05.png)

</details>

<details>

<summary>Autofill main data without a session</summary>

![](./images/06.png)
![](./images/07.png)
![](./images/08.png)
![](./images/09.png)
![](./images/10.png)
![](./images/11.png)
![](./images/12.png)
![](./images/13.png)
![](./images/14.png)
![](./images/15.png)
![](./images/16.png)

</details>

<details>

<summary>Save submission data to inbox</summary>

![](./images/17.png)
![](./images/18.png)

</details>

<details>

<summary>Save submission data from inbox to main data</summary>

![](./images/19.png)
![](./images/20.png)
![](./images/21.png)
![](./images/22.png)

</details>

<details>

<summary>Autofill submission data without a session</summary>

![](./images/23.png)
![](./images/24.png)
![](./images/25.png)
![](./images/26.png)
![](./images/27.png)
![](./images/28.png)
![](./images/29.png)
![](./images/30.png)
![](./images/31.png)

</details>

(Save submission data to inbox)<br>
(Save submission data from inbox to main data)<br>
(Autofill submission data without a session)

<details>

<summary>Autofill from reference without a session</summary>

![](./images/32.png)
![](./images/33.png)
![](./images/34.png)
![](./images/35.png)
![](./images/36.png)
![](./images/37.png)

</details>