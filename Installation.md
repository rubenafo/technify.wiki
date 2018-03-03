## Installation

The quickest way is to use pip, which will install all the dependencies (basically pandas and ta-lib wrappers):
```bash
pip install technify
```

If you intend to use Quandl often, getting a [API key](https://docs.quandl.com/docs#section-authentication) is advised to skip the 50 calls/day limit.   
Technify will try to read that key from the user's .bashrc:
```bash
export QUANDL_TOKEN="your_API_key"
```