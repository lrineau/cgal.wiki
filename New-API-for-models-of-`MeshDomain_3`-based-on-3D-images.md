My plan is to deprecate [`CGAL::Gray_image_mesh_domain_3`] and
[`CGAL::Labeled_image_mesh_domain_3`] in favor of new constructors of
[`CGAL::Labeled_mesh_domain_3`].

  [`CGAL::Gray_image_mesh_domain_3`]:    https://doc.cgal.org/4.11/Mesh_3/classCGAL_1_1Gray__image__mesh__domain__3.html
  [`CGAL::Labeled_image_mesh_domain_3`]: https://doc.cgal.org/4.11/Mesh_3/classCGAL_1_1Labeled__image__mesh__domain__3.html
  [`CGAL::Labeled_mesh_domain_3`]:       https://doc.cgal.org/4.11/Mesh_3/classCGAL_1_1Labeled__mesh__domain__3.html

The API of those constructors would be similar (I simplify) to:

``` c++
template <class GT>
class Labeled_image_mesh_domain_3 {
public:
  template <typename Functor>
  Labeled_image_mesh_domain_3(CGAL::Image_3 image,
                              Functor image_values_to_subdomain_indices,
                              double relative_error_bound = 1e-6);
  // [...]
};
```

The problem is that I need to distinguish between:
  - a gray image for which I will use trilinear interpolation, and
  - a labeled image, for which I will use no interpolation, or a *labeled*
    trilinear interpolation.

So the new constructors will use a tag:

``` c++
template <class GT>
class Labeled_image_mesh_domain_3 {
public:
  template <typename Functor>
  Labeled_image_mesh_domain_3(CGAL::Image_3 image,
                              CGAL::Gray_image_mesh_domain_tag,
                              Functor image_values_to_subdomain_indices,
                              double relative_error_bound = 1e-6);

  template <typename Functor>
  Labeled_image_mesh_domain_3(CGAL::Image_3 image,
                              CGAL::Labeled_image_mesh_domain_tag,
                              Functor image_values_to_subdomain_indices,
                              double relative_error_bound = 1e-6);
  // [...]
};
```
The precise name of those tags does not matter.

Alternatively, I can use [named constructors], with static class functions acting
as constructors:

``` c++
template <class GT>
class Labeled_image_mesh_domain_3 {
public:
  template <typename Functor>
  static
  Labeled_image_mesh_domain_3<GT>
  gray_image_mesh_domain(CGAL::Image_3 image,
                         CGAL::Gray_image_mesh_domain_tag,
                         Functor image_values_to_subdomain_indices,
                         double relative_error_bound = 1e-6);

  template <typename Functor>
  static
  Labeled_image_mesh_domain_3<GT>
  labeled_image_mesh_domain(CGAL::Image_3 image,
                            CGAL::Labeled_image_mesh_domain_tag,
                            Functor image_values_to_subdomain_indices,
                            double relative_error_bound = 1e-6);
  // [...]
};
```

  [named constructors]: https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms/Named_Constructor

Which solution do you prefer:
  1. constructors using a tag, or
  2. static class functions acting as [named constructors]?

I personally prefer the [named constructors]:
  - their names map easily from the named of the deprecated classes they
    replaced,
  - they are easier to implement (because there are a lot more parameters,
    and I use the Boost Parameters library),

but as far as I know that would be the first time we use the [named
constructors] pattern.

Concrete usage would be:
``` c++
typedef CGAL::Labeled_mesh_domain_3<CGAL::Epick> Domain;

// using named constructors:
Domain domain = Domain::gray_image_mesh_domain(my_image, my_functor);

// using the constructors with tags:
Domain domain(my_image, CGAL::Gray_image_mesh_domain_tag(), my_functor);
```
