Welcome to the ThenInclude wiki!

`

namespace Including
{

using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Data.Entity;
using System.Linq;
using System.Text;


    public class User
    {
        public User()
        {
            BooksRead = new HashSet<Book>();
        }
        [Key]
        public int Id { get; set; }
        public string Name { get; set; }
        public ICollection<Book> BooksRead { get; set; }
    }

    public class Book
    {
        public Book()
        {
            Ratings = new HashSet<Rating>();
            ReadBy = new HashSet<User>();
        }

        [Key]
        public int Id { get; set; }

        public string Name { get; set; }

        public ICollection<Rating> Ratings { get; set; }
        public ICollection<User> ReadBy { get; set; }

    }

    public class Rating
    {
        [Key]
        public int Id { get; set; }
        public int UserId { get; set; }
        public User Reader { get; set; }
        public int BookId { get; set; }
        public Book Book { get; set; }
        public int Value { get; set; }
    }

    public class Context : DbContext
    {
        public Context() : base("UserContext")
        {

        }
        public DbSet<User> Users { get; set; }
        public DbSet<Book> Books { get; set; }
        public DbSet<Rating> Ratings { get; set; }
    }

    class Program
    {
        static void Main(string[] args)
        {
            using (var context = new Context())
            {
                var usersBookRating = context.Users
                    .Including(x => x.BooksRead)
                    .ThenIncluding(x => x.Ratings).ToList();

                foreach (var user in usersBookRating)
                {
                    Console.WriteLine(user.GetText());
                }

            }
            Console.ReadLine();
        }
    }

    static class UserTextHelper
    {
        public static string GetText(this User user)
        {
            var sb = new StringBuilder();

            sb.AppendLine(user.Name);
            foreach (var book in user.BooksRead)
            {
                sb.AppendLine($"\t{book.Name}");
                foreach (var rating in book.Ratings)
                {
                    sb.AppendLine($"\t\t{rating.Value}");
                }
            }
            return sb.ToString();
        }
    }
}

`