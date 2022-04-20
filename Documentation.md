scikit-mobility uses the [numpydoc](https://numpydoc.readthedocs.io/en/latest/format.html) documentation format. Please learn it and use it when contributing to the library.

## How to document functions

1. After the three double quotes briefly specify the name of the function followed by a period. Example: for function `radius_of_gyration` it would be "Radius of gyration."
2. Next, add a blank line and enter an extended and detailed description of the function, including where possible a formal definition of the implemented mathematical concept. The [numpydoc guide](https://numpydoc.readthedocs.io/en/latest/format.html) provides instructions for writing mathematical formulas. As an example of good practice, refer to the functions in the `skmob/measures/individual.py` file.
3. The function's arguments must be clearly specified under the **Parameters** section. For all arguments with default values, specify in the argument description what the default value is and, when applicable, the set of possible values.
4. The values returned by the function must be specified under the section **Returns**.
5. Add an **Examples** section that contains one or more examples of how to use the function on a public dataset. Assuming that the user has correctly installed the library, these examples should work simply by copying and pasting the code. The examples should be based on datasets loaded from a public URL (again, see examples in `skmob/measures/individual.py`). 
6. When appropriate, each function must include one or more bibliographic references under the **References** section. Use the following format for the references: the first letter of the surname of each author plus the date of the paper in 4 digits. Example: the scikit-mobility paper [on arxiv](https://arxiv.org/abs/1907.07062) would be [PSBP2019]. If there are several papers with the same code, add a progressive alphabetical letter after the year (e.g., [PSBP2019a]). It is recommended to cite the bibliographic reference(s) in the formal description of the function (point 2). To retrieve a reference use the code followed by an underscore (example: [PSBP2019] _). The format of the bibliographic reference must be the [APA format](http://libraryguides.vu.edu.au/apa-referencing/conference-proceedings).
7. If the function is particularly slow or if it requires preprocessing steps (for example sorting the `TrajDataFrame` in ascending order by time), specify it in a **Warnings** section.
8. Lastly, you can optionally add a **See Also** section to specify conceptually related functions.

## Example of well documented function in scikit-mobility:
```
"""Radius of gyration.
    
    Compute the radii of gyration (in kilometers) of a set of individuals in a TrajDataFrame.
    The radius of gyration of an individual :math:`u` is defined as [GHB2008]_ [PRQPG2013]_: 
    
    .. math:: 
        r_g(u) = \sqrt{ \\frac{1}{n_u} \sum_{i=1}^{n_u} dist(r_i(u) - r_{cm}(u))^2}
    
    where :math:`r_i(u)` represents the :math:`n_u` positions recorded for :math:`u`, and :math:`r_{cm}(u)` is the center of mass of :math:`u`'s trajectory. In mobility analysis, the radius of gyration indicates the characteristic distance travelled by :math:`u`.
    Parameters
    ----------
    traj : TrajDataFrame
        the trajectories of the individuals.
    
    show_progress : boolean, optional
        if True, show a progress bar. The default is True.
    
    Returns
    -------
    pandas DataFrame
        the radius of gyration of each individual.
    
    Examples
    --------
    >>> import skmob
    >>> from skmob.measures.individual import radius_of_gyration
    >>> url = "https://snap.stanford.edu/data/loc-brightkite_totalCheckins.txt.gz"
    >>> df = pd.read_csv(url, sep='\\t', header=0, nrows=100000, 
                 names=['user', 'check-in_time', 'latitude', 'longitude', 'location id'])
    >>> tdf = skmob.TrajDataFrame(df, latitude='latitude', longitude='longitude', datetime='check-in_time', user_id='user')
    >>> rg_df = radius_of_gyration(tdf)
    >>> print(rg_df.head())
       uid  radius_of_gyration
    0    0         1564.436792
    1    1         2467.773523
    2    2         1439.649774
    3    3         1752.604191
    4    4         5380.503250    
    References
    ----------
    .. [GHB2008] González, M. C., Hidalgo, C. A. & Barabási, A. L. (2008) Understanding individual human mobility patterns. Nature, 453, 779–782, https://www.nature.com/articles/nature06958.
    .. [PRQPG2013] Pappalardo, L., Rinzivillo, S., Qu, Z., Pedreschi, D. & Giannotti, F. (2013) Understanding the patterns of car travel. European Physics Journal Special Topics 215(1), 61-73, https://link.springer.com/article/10.1140%2Fepjst%2Fe2013-01715-5
    See Also
    --------
    k_radius_of_gyration
    """
```

