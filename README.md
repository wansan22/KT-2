# KT-2
// Hero.cs
public abstract class Hero
{
    public string Name { get; protected set; }
    public int Level { get; protected set; }

    public Hero(string name, int level = 1)
    {
        Name = name;
        Level = level;
    }

    public abstract void UseAbility();

    public virtual void LevelUp()
    {
        Level++;
        Console.WriteLine($"{Name} повысил уровень до {Level}!");
    }
}

// IMagicUser.cs
public interface IMagicUser
{
    void CastSpell();
}

// IPhysicalFighter.cs
public interface IPhysicalFighter
{
    void Attack();
}

// Wizard.cs
public class Wizard : Hero, IMagicUser
{
    public Wizard(string name, int level = 1) : base(name, level) { }

    public override void UseAbility()
    {
        Console.WriteLine($"{Name} использует магическую способность!");
        CastSpell();
    }

    public void CastSpell()
    {
        Console.WriteLine($"{Name} (Уровень {Level}) произносит мощное заклинание!");
    }
}

// Warrior.cs
public class Warrior : Hero, IPhysicalFighter
{
    public Warrior(string name, int level = 1) : base(name, level) { }

    public override void UseAbility()
    {
        Console.WriteLine($"{Name} использует боевую способность!");
        Attack();
    }

    public void Attack()
    {
        Console.WriteLine($"{Name} (Уровень {Level}) наносит сокрушительный удар!");
    }
}

// Paladin.cs
public class Paladin : Hero, IMagicUser, IPhysicalFighter
{
    public Paladin(string name, int level = 1) : base(name, level) { }

    public override void UseAbility()
    {
        Console.WriteLine($"{Name} использует божественную способность!");
        Attack();
        CastSpell();
    }

    public void CastSpell()
    {
        Console.WriteLine($"{Name} (Уровень {Level}) призывает божественную защиту!");
    }

    public void Attack()
    {
        Console.WriteLine($"{Name} (Уровень {Level}) атакует с божественной силой!");
    }
}

// GameSettings.cs
public static class GameSettings
{
    public static int MaxLevel { get; set; } = 100;

    public static bool IsLevelValid(int level)
    {
        return level < MaxLevel;
    }
}

// HeroManager.cs
using System;
using System.Collections.Generic;
using System.Linq;

public class HeroManager<T> where T : Hero
{
    private List<T> heroes = new List<T>();

    public void AddHero(T hero)
    {
        heroes.Add(hero);
        Console.WriteLine($"Герой {hero.Name} добавлен в менеджер!");
    }

    public void LevelUpHero(string name)
    {
        var hero = heroes.FirstOrDefault(h => h.Name == name);
        if (hero != null)
        {
            if (GameSettings.IsLevelValid(hero.Level))
            {
                hero.LevelUp();
            }
            else
            {
                Console.WriteLine($"Невозможно повысить уровень {name}. Достигнут максимальный уровень {GameSettings.MaxLevel}!");
            }
        }
        else
        {
            Console.WriteLine($"Герой с именем {name} не найден!");
        }
    }

    public void DisplayHeroes()
    {
        Console.WriteLine("\n=== СПИСОК ГЕРОЕВ ===");
        foreach (var hero in heroes)
        {
            Console.WriteLine($"Имя: {hero.Name}, Уровень: {hero.Level}");
        }
        Console.WriteLine("=====================\n");
    }

    public void UseAllAbilities()
    {
        Console.WriteLine("\n=== ИСПОЛЬЗОВАНИЕ СПОСОБНОСТЕЙ ===");
        foreach (var hero in heroes)
        {
            hero.UseAbility();
        }
        Console.WriteLine("==================================\n");
    }
}

// Program.cs
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("=== СИСТЕМА УПРАВЛЕНИЯ ГЕРОЯМИ ===\n");

        // Создание героев
        var wizard = new Wizard("Мерлин", 5);
        var warrior = new Warrior("Артур", 3);
        var paladin = new Paladin("Тирион", 7);

        // Создание менеджера героев
        var heroManager = new HeroManager<Hero>();

        // Добавление героев
        heroManager.AddHero(wizard);
        heroManager.AddHero(warrior);
        heroManager.AddHero(paladin);

        // Отображение героев
        heroManager.DisplayHeroes();

        // Использование способностей
        heroManager.UseAllAbilities();

        // Повышение уровней
        heroManager.LevelUpHero("Мерлин");
        heroManager.LevelUpHero("Артур");
        heroManager.LevelUpHero("Несуществующий"); // Тест ошибки

        // Проверка ограничения максимального уровня
        Console.WriteLine($"Максимальный уровень: {GameSettings.MaxLevel}");

        // Создание героя с максимальным уровнем для теста
        var maxLevelHero = new Warrior("Максимус", GameSettings.MaxLevel - 1);
        heroManager.AddHero(maxLevelHero);
        heroManager.LevelUpHero("Максимус"); // Должен достичь максимума
        heroManager.LevelUpHero("Максимус"); // Должен выдать ошибку

        // Финальное отображение героев
        heroManager.DisplayHeroes();

        // Демонстрация работы с интерфейсами
        Console.WriteLine("\n=== РАБОТА С ИНТЕРФЕЙСАМИ ===");
        
        if (wizard is IMagicUser magicUser)
        {
            magicUser.CastSpell();
        }

        if (warrior is IPhysicalFighter fighter)
        {
            fighter.Attack();
        }

        if (paladin is IMagicUser magicPaladin && paladin is IPhysicalFighter fighterPaladin)
        {
            magicPaladin.CastSpell();
            fighterPaladin.Attack();
        }

        Console.WriteLine("\nПрограмма завершена!");
    }
}
