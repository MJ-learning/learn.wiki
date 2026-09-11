1. 
// - Получить список картинок из сервера getServerImagesApi();
// - Получить список новых картинок getNewImagesApi();
// - Отфильтровать список картинок, оставив те, которых нет на сервере
// - Добавить новые картинки на сервер saveImageToServer(url: string)
// - Картинки должны добавляться в очереди (Одновременно можно добавлять не более 2)

const mockServerImages = [
    {
        "id": 1,
        "url": "https://example.com/image1.jpg"
    },
    {
        "id": 2,
        "url": "https://example.com/image2.jpg"
    },
    {
        "id": 3,
        "url": "https://example.com/image3.jpg"
    },
    {
        "id": 4,
        "url": "https://example.com/image4.jpg"
    },
    {
        "id": 5,
        "url": "https://example.com/image5.jpg"
    },
    {
        "id": 6,
        "url": "https://example.com/image6.jpg"
    },
];
const mockNewImages = [
    "https://example.com/image5.jpg",
    "https://example.com/image6.jpg",
    "https://example.com/image7.jpg",
    "https://example.com/image8.jpg",
    "https://example.com/image9.jpg",
];

function saveImageToServer(url) {
    return new Promise(resolve => {
        setTimeout(() => resolve(url), 1000)
    })
}

function getServerImagesApi() {
    return new Promise(resolve => {
        setTimeout(() => resolve(mockServerImages), 1000)
    })
}

function getNewImagesApi() {
    return new Promise(resolve => {
        setTimeout(() => resolve(mockNewImages), 1000)
    })
}

function parsingNewImages() {
  
}