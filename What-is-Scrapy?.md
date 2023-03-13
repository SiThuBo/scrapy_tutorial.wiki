
Scrapy is a web crawling framework that provides a way to extract data from websites. The framework consists of several components, including:

1. Spider: A spider is a program that defines how to crawl a website, what URLs to follow, and how to extract data from web pages. In Scrapy, a spider is a Python class that inherits from the scrapy.Spider class.

2. Item: An item is a container that holds the data extracted by a spider. It is a simple Python class that defines the fields of the data and their values.

3. Pipeline: A pipeline is a processing component that takes the extracted data from a spider and performs additional processing, such as cleaning the data or storing it in a database. In Scrapy, a pipeline is a Python class that implements specific methods to process the items.

4. Selector: A selector is a tool that allows you to extract specific parts of a web page by specifying the HTML element and its attributes. Scrapy provides a built-in selector called scrapy.selector.Selector that allows you to extract data from web pages.

When you run a Scrapy spider, it starts by sending a request to the URL specified in the spider. The spider then follows the links on the page to other URLs, and continues to extract data until there are no more URLs to follow. Each time data is extracted from a web page, it is stored in an item. When the spider has finished crawling the website, the items are passed through a pipeline, where they are processed and stored.

Overall, Scrapy is a powerful and flexible framework for web scraping that provides a way to extract and process data from websites in a structured manner.

[Scrapy Official Documentation](https://docs.scrapy.org/en/latest/)

***
## step by step to create a Scrapy project with an item pipeline that stores scraped data in MySQL:
1. Install Scrapy and the MySQL connector for Python:
`
pip install scrapy mysql-connector-python
`

2. Create a new Scrapy project using the scrapy startproject command:
`
scrapy startproject scrapy_tutorial
`

3. Create the spider:
`
scrapy genspider myspider scm-mm.com
`

4. Define a custom item in the items.py file that represents the data you want to scrape:
```
import scrapy


class PortfolioItem(scrapy.Item):
    title = scrapy.Field()
    details_link = scrapy.Field()
    image = scrapy.Field()

```

5. Create a new Python file in the project directory to define the item pipeline. For example, create pipelines.py and define the pipeline class as follows:
```
import mysql.connector


class ScrapyTutorialPipeline:

    def __init__(self, mysql_host, mysql_port, mysql_user, mysql_password, mysql_database):
        self.mysql_host = mysql_host
        self.mysql_port = mysql_port
        self.mysql_user = mysql_user
        self.mysql_password = mysql_password
        self.mysql_database = mysql_database

    @classmethod
    def from_crawler(cls, crawler):
        return cls(
            mysql_host=crawler.settings.get('MYSQL_HOST'),
            mysql_port=crawler.settings.get('MYSQL_PORT'),
            mysql_user=crawler.settings.get('MYSQL_USER'),
            mysql_password=crawler.settings.get('MYSQL_PASSWORD'),
            mysql_database=crawler.settings.get('MYSQL_DATABASE')
        )

    def open_spider(self, spider):
        self.conn = mysql.connector.connect(
			host=self.mysql_host,
			port=self.mysql_port,
			user=self.mysql_user,
			password=self.mysql_password,
		)

        self.curr = self.conn.cursor()

        # Create the database if it doesn't exist
        self.curr.execute(f"CREATE DATABASE IF NOT EXISTS {self.mysql_database}")
        self.conn.commit()

        # Select the database
        self.curr.execute(f"USE {self.mysql_database}")

        # Create the table if it doesn't exist
        self.curr.execute("""
            CREATE TABLE IF NOT EXISTS portfolio (
                id INT AUTO_INCREMENT PRIMARY KEY,
                title VARCHAR(255),
                details_link VARCHAR(255),
                image VARCHAR(255)
            )
        """)
        self.conn.commit()

    def close_spider(self, spider):
        self.conn.close()

    def process_item(self, item, spider):
        cursor = self.conn.cursor()
        cursor.execute(
        """insert into portfolio (title, details_link, image) values (%s, %s, %s)""",
        (
            item['title'],
            item['details_link'],
            item['image']
        ))
        self.conn.commit()
        cursor.close()

```
This pipeline class defines a MySQL connection that will be used to store scraped data in a table called mytable with two columns (field1 and field2). You can add more fields to the table as needed.

6. In the settings.py file, add the following lines to enable the item pipeline and set the MySQL connection parameters:
```
ITEM_PIPELINES = {
   "scrapy_tutorial.pipelines.ScrapyTutorialPipeline": 300,
}

# ------------------------------
# MYSQL
# ------------------------------
MYSQL_HOST = '172.17.0.1'
MYSQL_PORT = 3306
MYSQL_USER = 'root'
MYSQL_PASSWORD = 'root'
MYSQL_DATABASE = 'scraped_data'
```

7. Modify the spider code to yield the custom item and pass it through the item pipeline:
```
import scrapy

from scrapy_tutorial.items import PortfolioItem


class MyspiderSpider(scrapy.Spider):
    name = "myspider"
    allowed_domains = ["scm-mm.com"]
    start_urls = ['https://scm-mm.com/en/portfolio/']

    def parse(self, response):
        for data in response.css('div.portfolio-content ul.contents li'):
            item = PortfolioItem()

            item['title'] = data.css('div.port-txt p.port-tit::text').get()
            item['details_link'] = data.css('a::attr(href)').get()
            item['image'] = data.css('div.port-img img::attr(src)').get()

            yield item

```
8. To run the spider:
```
scrapy crawl myspider -s MYSQL_HOST='localhost' -s MYSQL_USER='root' -s MYSQL_PASSWORD='root' -s MYSQL_DATABASE='scraped_data'
```