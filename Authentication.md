# Http Basic Authentication

add authentication headers to the spider using 'basic_auth_header' from 'w3lib.http' and 'start_requests' to make authenticated requests.
```
import scrapy
from w3lib.http import basic_auth_header


class MySpider(scrapy.Spider):
    name = "myspider"
    allowed_domains = ['example.com']
    start_urls = ['http://example.com']

    def start_requests(self):
        auth_header = basic_auth_header('datora_seattle_staging', 'datora')
        headers = {'Authorization': auth_header}
        for url in self.start_urls:
          yield scrapy.Request(url, headers=headers)

    def parse(self, response):
        for product in response.css('div.product'):
            item = {
                'name': product.css('a.name::text').get(),
                'price': product.css('span.price::text').get(),
            }
            yield item
        # for pagination
        next_page = response.css('a.next::attr(href)').get()
        if next_page:
            yield response.follow(next_page, headers=response.request.headers, callback=self.parse)

```

# Authentication with token (login)

building a spider to log in to a website before scraping data.
```

import scrapy


class LoginSpider(scrapy.Spider):

    name = "login"
    start_urls = [
        "https://example.com/login"
    ]

    def parse(self, response):
        # Extract the authenticity token from the login form
        token = response.css('input[name="authenticity_token"]::attr(value)').get()
        # Create a FormRequest with the login credentials and submit it
        yield scrapy.FormRequest.from_response(
            response,
            formdata={
                'staff[email]': 'your_email',
                'staff[password]': 'your_password',
                'authenticity_token': token
            },
            callback=self.after_login
        )

    def after_login(self, response):
        # Check if the login was successful
        if "login successful" in response.text:
            self.logger.info("Login successful!")

            # Start scraping the website as a logged-in user
            # ...
        else:
            self.logger.error("Login failed!")


```