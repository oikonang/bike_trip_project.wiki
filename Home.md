#### Welcome to "The Bike Trip Project" **wiki**!
```python
/usr/local/lib/python2.7/site-packages/filterpy/kalman/sigma_points.pyc in sigma_points(self, x, P)
    142 
    143         sigmas = np.zeros((2*n+1, n))
--> 144         sigmas[0] = x
    145         for k in range(n):
    146             sigmas[k+1]   = self.subtract(x, -U[k])

```
```
/usr/local/lib/python2.7/site-packages/filterpy/kalman/sigma_points.pyc in sigma_points(self, x, P)
    142 
    143         sigmas = np.zeros((2*n+1, n))
--> 144         sigmas[0] = x
    145         for k in range(n):
    146             sigmas[k+1]   = self.subtract(x, -U[k])

```
Here, you may find interesting information concerning *technical documentation*, *methodology*, *references*, etc related to this project. Use the **table of contents** on the *right* to navigate to the section related to what you are looking for.

> * In case you want to check or use the **open-source code** related to any of the sections you read on the wiki, navigate to the **<> Code** tab on top of this page.

> * In case you want to download the **raw data** collected and parse it yourself, you may find it [here](https://github.com/oikonang/bike_trip_project/tree/master/data_manging/python_data) The only one missing is the sleep related data which has been manually created and hasn't been parsed.

> * In case you want to use the already **parsed data** for your own visualizations or if you want to check the code used for each visualization on the website, you may find it [here](https://github.com/oikonang/bike_trip_project/tree/master/d3_visualizations).

### Enjoy!
