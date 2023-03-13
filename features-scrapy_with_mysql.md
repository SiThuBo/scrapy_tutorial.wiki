### scrapy_tutorial/spiders/myspider.py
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

The above spider is designed to scrape data from the 'https://scm-mm.com/en/portfolio/' webpage.

The spider class 'MyspiderSpider' inherits from Scrapy's 'Spider' class and has the following attributes:

'name': a string that identifies the spider
'allowed_domains': a list of domain names that the spider is allowed to crawl
'start_urls': a list of URLs to start crawling from
The spider's main functionality is implemented in the 'parse' method, which is called for each page that the spider crawls. In this case, the 'parse' method extracts information from the HTML response of the start URL.

The spider extracts data from the HTML response using Scrapy's CSS selectors. The 'response.css' method returns a selector list, which can be further processed using other methods. The spider extracts the title, details link, and image URL for each portfolio item listed on the page.

The spider creates a new 'PortfolioItem' object for each item it extracts and assigns the extracted data to the corresponding attributes of the item. The 'yield' statement returns the item to the Scrapy engine, which then processes it further according to the settings specified in the Scrapy project.

Overall, this spider is designed to extract portfolio data from the scm-mm.com website and store it in a structured format using Scrapy's item pipeline.

***
### scrapy_tutorial/items.py
```
import scrapy

class PortfolioItem(scrapy.Item):
    title = scrapy.Field()
    details_link = scrapy.Field()
    image = scrapy.Field()
```

The 'PortfolioItem' class defines the structure of the data to be collected for each portfolio item extracted by the spider. The class inherits from Scrapy's 'Item' class and has three attributes:

* 'title': a string that stores the title of the portfolio item
* 'details_link': a string that stores the URL of the portfolio item details page
* 'image': a string that stores the URL of the portfolio item image
Each attribute is defined as a Scrapy Field object, which can hold data of various types such as strings, numbers, or dates. In this case, each attribute is defined as a string Field.


***
### scrapy_tutorial/pipelines.py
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
The 'ScrapyTutorialPipeline' class defines the pipeline's behavior, which involves processing the scraped items and storing the extracted data in a MySQL database. The class inherits from Scrapy's 'object' class and has four methods:

* 'init': initializes the class with the database connection parameters passed as arguments
* 'from_crawler': creates a new instance of the class with the parameters obtained from the Scrapy settings
* 'open_spider': creates a connection to the database, creates the required database and table if they do not exist
* 'process_item': inserts the data into the table for each item scraped by the spider
* 'close_spider': closes the database connection
The pipeline uses MySQL Connector Python module to establish the connection and execute the SQL queries. The pipeline's behavior is defined by the 'process_item' method, which inserts the scraped item data into the 'portfolio' table using a SQL insert statement.

The pipeline is activated by adding it to the ITEM_PIPELINES setting in the Scrapy project's settings.py file. The pipeline will then be executed for each item scraped by the spider.
