# Models
A model is typically used to store and handle the logic of data. We advise you map them on your database, but there's no rule about this. Eitherway, store them in `application/models`, and load them via [Load](load).

This is, however, just a parent model, so store some abstract functions here, or change the constructor to make an awesome auto-saving model. Or don't, whatever.