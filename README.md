# Assignment 4-2 React Open Source Project Customizing & Deployment

## 소스 코드 선택 이유
제가 이 소스코드를 선택한 이유는 작성 기준 오늘, 12월 20일에 비가 오는 것을 미처 알지 못하고 쩔쩔맸기 때문입니다.
우산도 미처 준비하지 못하고 퇴거 준비를 하고, 아직도 정신이 없는 하루를 보내고 있는데, 적어도 이런 Weather App을 자세히 보았다면
그래도 대비라도 할 수 있었지 않았을까 해서입니다.

또 다른 이유로는 지금에서야 보는 것이지만 Vite를 사용하면서,
components도 파트별로 다 간편하게 나뉘어져 있고, 
그리고 다운로드한 사람의 Weather API를 만든 .env 안에 넣어서 사용하는 간단하다면 간단한 구조를 가지고 있었기 때문입니다.

## 주요 기능


CRUD - async(), await()를 이용해서 데이터를 fetch하고, 그 데이터를 처리하는 기능

Bootstrap - CSS Framework 최적화와 일관성 있게 제공하는 asset을 display하는 기능

weatherAPI - 날씨 API를 가져와서 실시간 및 이후 날씨 데이터를 가져올 수 있는 기능

## Source Code Exploration

### Project Structure

index.html - 이 프로그램의 메인이자 .jsx 파일들을 불러와 브라우저에서 처리할 수 있게 하는 베이스.

apiBed.jsx - async-await로 weather API를 이용해 날씨 데이터를 불러올 수 있게 하는 파일.

### React Component

welcomeBox.jsx - 초기 검색창 및 버튼. input으로 원하는 장소, 혹은 버튼으로 지정한 장소의 데이터를 api로 가져와서 changeData(result)를 실행한다.

### Code Analysis

const url = `https://api.openweathermap.org/geo/1.0/direct?q=${city}&limit=${limit}&appid=${appid}`
    try {
        const resp = await fetch(url);
        const data = await resp.json();
        if (data.length) {
            // console.log(data.length);
            return data.map((d) => {
                return { name: d.name, state: d.state, country: d.country, lat: d.lat, lon: d.lon }
            });
        }
        throw new Error('City not FOUND');
    } catch (err) {
        // console.log(err);
        return null;
    }

35줄 - api url을 url이라는 variable에 저장 및 const로 값이 변하지 않게 해준다.

36~45 - fetch를 진행하되 await()로 처리해 정상적으로 처리될 수 있게 하고, fetch된 데이터를 const data= 로 resp.json()에 저장한 다음 form에 저장한다.

### Customizing

셋 다 welcomeBox.jsx 안에서 변경했습니다.

Text - 2번 버튼을 '카트만두'로 수정

Style - 2번 버튼을 #FFA500 으로 수정

UI/Data - text에 맞춰서 handleQuickSearch(data) 의 data를 카트만두로 수정

### Weekly Review

사실 다 배운 지금에서야 작성하는 것이라 너무나 아쉽지만, 그래도 새롭게 배웠을 내용은 react의 구조, 곧 .jsx와 components를 사용해 어떻게 Vite로 deploy되는지,
async()랑 await로 어떻게 api를 가져오고, 어떻게 처리 과정을 거치는지, 그리고 .env로 api key를 얻어서 사용하는지 배웠을 것 같습니다.

어려웠던 점은 return에 bootstrap, 그리고 html까지 일부 가미되다 보니 content. 같은 코드가 조금 읽기 어려웠던 점이었습니다.

AI는 이번 과제에서는 일절 사용하지 않았습니다.

# DKU Weather App

This is a simple weather dashboard built using React and powered by WeatherApi and OpenWeatherMap.

![DKU Weather App Home page](wmOne.png)

# Getting started with the project

* Clone the repository.
* Run `npm install` to install the necessary dependencies.
* create a `.env` file and add the API keys.
```
VITE_OWM_API=<OpenWeatherMap_API_KEY>
VITE_WA_API=<WeatherApi_API_KEY>
```
* Run `npm run dev` to start the development server.

# Contribution Guidelines

Love to have your contribution aboard, please follow the following guidelines to contribute:

* Fork the repository.
* Create a new branch for your changes.
* Make your changes and commit them.
* Open a pull request to the master branch.
* Add a detailed description about the changes.

# License
The project is under MIT License.

# Acknowledgements

* Real-time weather API [WeatherAPI](https://www.weatherapi.com/)
* Search/Autocomplete API [OpenWeatherMap](https://openweathermap.org/)
* UI inspired from [Budiarti](https://dribbble.com/shots/16833006-Weather-App-Dashboard-Design), [React Icons](https://react-icons.github.io/react-icons/)

# Built with
[![React][React.js]][React-url]
[![Bootstrap][Bootstrap.com]][Bootstrap-url]
[![vercel][vercel.com]][vercel-url]


[React.js]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://reactjs.org/

[Bootstrap.com]: https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white
[Bootstrap-url]: https://getbootstrap.com

[Vercel.com]: https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white
[vercel-url]: https://vercel.com